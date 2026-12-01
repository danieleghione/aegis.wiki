# Installazione su Kubernetes

Questa guida installa Aegis in un cluster Kubernetes con tre file di configurazione. Funziona con qualunque tipo di bilanciatore (MetalLB, bilanciatori dei cloud provider, IP o nome DNS assegnato) e anche senza bilanciatore, con un Service di tipo NodePort.

È disponibile un [video](Video-dimostrativo) di circa 3 minuti che mostra l'installazione e il primo avvio.

Indice: [requisiti](#1-requisiti) · [file](#2-scaricare-i-file) · [immagine](#3-accesso-allimmagine) · [storage](#4-storage) · [rete](#5-scegliere-la-rete) · [installazione](#6-installazione) · [primo accesso](#7-primo-accesso) · [gestione](#8-gestione) · [problemi](#10-risoluzione-dei-problemi)

## Che cosa viene installato

Nel namespace `aegis` viene creato un Deployment con **un solo Pod** composto da sette contenitori:

| Contenitore | Funzione |
|---|---|
| `db` | PostgreSQL 17, con volume persistente |
| `aegis` | control plane (API, console web, worker) |
| `proxy` | nginx: termina TLS e inoltra al control plane |
| `init` | emette i token dei runner appena esiste la prima organizzazione |
| `runner-untrusted-1`, `runner-untrusted-2` | pool di esecuzione per codice proposto (un processo nuovo per ogni job) |
| `runner-trusted` | pool di esecuzione per codice integrato |

Prima dell'avvio dei contenitori girano quattro init container: `net` (determina l'indirizzo pubblico), `volumes` (permessi), `config-init` (genera la password del database) e `certs` (CA interna e certificato del server).

Oltre al Deployment vengono creati nove PersistentVolumeClaim, un ServiceAccount con un permesso di sola lettura sul proprio Service, un ConfigMap con la configurazione di nginx e, a scelta, un Service di tipo LoadBalancer o NodePort.

## 1. Requisiti

| Elemento | Requisito |
|---|---|
| Kubernetes | 1.27 o successivo |
| Architettura dei nodi | amd64 (l'immagine non è pubblicata per ARM) |
| Risorse | almeno 2 vCPU e 4 GiB di memoria liberi sul nodo che ospita il Pod |
| Storage | una StorageClass che fornisce volumi `ReadWriteOnce` (vedi [sezione 4](#4-storage)) |
| Rete | un LoadBalancer funzionante **oppure** nodi raggiungibili sulle porte 30080 e 30443 |
| Strumenti | `kubectl` con accesso al cluster |

## 2. Scaricare i file

I file sono nella cartella `deploy/k8s` del repository:

| File | Contenuto |
|---|---|
| `aegis.yaml` | Deployment, volumi, permessi |
| `network-loadbalancer.yaml` | Service LoadBalancer e impostazioni di rete |
| `network-nodeport.yaml` | Service NodePort e impostazioni di rete |
| `storage-longhorn.yaml` | StorageClass facoltativa per Longhorn |

```bash
git clone https://github.com/danieleghione/aegis.git
cd aegis/deploy/k8s
```

Se il repository è privato `git clone` chiede le credenziali GitHub (nome utente e un token con accesso in lettura al repository).

## 3. Accesso all'immagine

I manifest usano `ghcr.io/danieleghione/aegis:1.1.0` (e `postgres:17`, `nginx:1.27-alpine` da Docker Hub).

**Pacchetto pubblico.** Non serve nulla: i nodi scaricano l'immagine direttamente.

**Pacchetto privato.** Crea nel namespace un Secret con un token GitHub di tipo **classic** con il solo permesso `read:packages` (Settings → Developer settings → Personal access tokens → Tokens (classic)). I token *fine-grained* non possono leggere i pacchetti di GitHub Container Registry e provocano un errore `403 Forbidden`.

```bash
kubectl create namespace aegis
kubectl -n aegis create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=<utente-github> \
  --docker-password=<token-classic>
```

Il Deployment fa riferimento al Secret `ghcr-pull`; se il pacchetto è pubblico il riferimento viene ignorato.

Per verificare il token prima di usarlo (deve rispondere `200`):

```bash
TOK=$(curl -s -u <utente-github>:<token-classic> \
  "https://ghcr.io/token?service=ghcr.io&scope=repository:danieleghione/aegis:pull" \
  | python3 -c "import sys,json;print(json.load(sys.stdin).get('token',''))")
curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $TOK" \
  -H "Accept: application/vnd.oci.image.index.v1+json" \
  https://ghcr.io/v2/danieleghione/aegis/manifests/1.1.0
```

## 4. Storage

Aegis chiede nove volumi `ReadWriteOnce`:

| Volume | Dimensione | Contenuto |
|---|---|---|
| `pgdata` | 5 GiB | database PostgreSQL |
| `data` | 5 GiB | repository Git, registro OCI, artefatti |
| `config` | 100 MiB | password del database, scelte della procedura guidata |
| `signer` | 100 MiB | chiavi di firma |
| `vault` | 100 MiB | chiavi di cifratura del vault |
| `escrow` | 1 GiB | copia dei manifesti di audit |
| `ca` | 50 MiB | chiave e certificato della CA interna |
| `tls` | 50 MiB | certificato del server |
| `runner-secrets` | 50 MiB | token dei runner |

I volumi non indicano nessuna StorageClass: usano quella **predefinita** del cluster. Controlla con:

```bash
kubectl get storageclass
```

La riga con `(default)` è quella usata. Funziona con qualunque provisioner: Longhorn, Ceph/Rook, OpenEBS, NFS con provisioner dinamico, `local-path`, EBS/gp3, Persistent Disk, Azure Disk e simili. Le dimensioni si cambiano modificando `storage:` nei PersistentVolumeClaim di `aegis.yaml`.

### Il cluster non ha una StorageClass predefinita

Scegli una delle strade.

**a) Rendere predefinita una StorageClass esistente**

```bash
kubectl patch storageclass <nome> \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

**b) Indicare la StorageClass solo per Aegis**, senza modificare il cluster: al momento dell'installazione sostituisci `<nome>`:

```bash
sed 's/spec: {accessModes/spec: {storageClassName: <nome>, accessModes/' aegis.yaml | kubectl apply -f -
```

**c) Il cluster non ha nessun provisioner** (installazione con kubeadm o simili). Installa un provisioner locale, per esempio il progetto open source *local-path-provisioner*, che crea i volumi su una cartella del nodo:

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.30/deploy/local-path-storage.yaml
kubectl patch storageclass local-path \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

I volumi `local-path` stanno su un solo nodo: il Pod resta legato a quel nodo e, se il nodo si perde, i dati con lui. Va bene per prove e piccole installazioni; per un uso serio preferisci uno storage replicato.

### Longhorn

Con Longhorn installato basta la StorageClass predefinita. Se vuoi una classe dedicata con due repliche e conservazione dei dati alla cancellazione dei volumi:

```bash
kubectl apply -f storage-longhorn.yaml
sed 's/spec: {accessModes/spec: {storageClassName: aegis-longhorn, accessModes/' aegis.yaml | kubectl apply -f -
```

Se un volume resta in `Pending` o il Pod non riesce ad agganciarlo, controlla che Longhorn sia sano (`kubectl -n longhorn-system get pods`) e che i nodi abbiano spazio sufficiente per il numero di repliche richiesto.

## 5. Scegliere la rete

L'indirizzo pubblico serve in due punti: nel certificato TLS interno (l'indirizzo deve comparire tra i nomi validi) e nei link generati dalla piattaforma. Il Pod lo determina all'avvio nel contenitore `net`:

1. se `PUBLIC_HOST` è valorizzato nel ConfigMap `aegis-network`, usa quel valore;
2. altrimenti attende che il LoadBalancer assegni un IP o un nome e usa quello.

### A. LoadBalancer (MetalLB, cloud, qualunque implementazione)

Usa `network-loadbalancer.yaml`: crea il Service `aegis` di tipo LoadBalancer sulle porte 80 e 443 e lascia `PUBLIC_HOST` vuoto. L'indirizzo è quello assegnato dal bilanciatore, sia esso un IP (MetalLB, bilanciatori on-premise) sia un nome DNS (bilanciatori dei cloud provider).

Requisiti: il bilanciatore deve assegnare un indirizzo. Con MetalLB servono almeno un `IPAddressPool` con indirizzi liberi e un `L2Advertisement` (o `BGPAdvertisement`):

```bash
kubectl -n metallb-system get ipaddresspools,l2advertisements
```

**IP preciso con MetalLB.** Rimuovi il commento all'annotazione nel Service:

```yaml
  annotations:
    metallb.universe.tf/loadBalancerIPs: "192.168.1.240"
```

Scegli un indirizzo del pool che non sia usato da altri dispositivi della rete (router, host, altri servizi): MetalLB non può sapere cosa c'è fuori dal cluster.

**Nome DNS fisso.** Se hai un record DNS che punta all'IP del bilanciatore, scrivilo in `PUBLIC_HOST` (per esempio `aegis.example.org`): il certificato e i link useranno il nome. Il record deve esistere già.

### B. NodePort (nessun bilanciatore)

Usa `network-nodeport.yaml`. Il Service espone la porta HTTP 30080 e la porta HTTPS 30443 su **ogni nodo**. Modifica il ConfigMap prima di applicarlo:

```yaml
data:
  PUBLIC_HOST: "192.168.1.10"   # IP o nome DNS con cui raggiungi i nodi
  HTTPS_PORT: "30443"
```

- `PUBLIC_HOST` è l'indirizzo che gli utenti digitano: l'IP di un nodo, un nome DNS che punta ai nodi, oppure l'indirizzo di un bilanciatore esterno che inoltra la porta 30443 ai nodi.
- Le porte 30080 e 30443 devono essere raggiungibili dai client (firewall e gruppi di sicurezza).
- Le porte si possono cambiare modificando `nodePort` nel Service e `HTTPS_PORT` nel ConfigMap con lo stesso valore. L'intervallo consentito dal cluster è di norma 30000-32767.
- Gli utenti aprono `https://<PUBLIC_HOST>:30443/ui/`.

Con più nodi, l'indirizzo scelto in `PUBLIC_HOST` è l'unico incluso nel certificato. Per più nomi aggiungi `AEGIS_EXTRA_NAMES` (vedi [Configurazione](Configurazione-e-segreti)).

### Ingress

Aegis usa HTTPS con un certificato proprio e un client Git/OCI che richiede il passaggio diretto di TLS. Un Ingress è utilizzabile solo in modalità *TLS passthrough* verso il Service; non è una configurazione provata. La strada consigliata è un LoadBalancer oppure un NodePort con un bilanciatore esterno davanti.

## 6. Installazione

```bash
kubectl create namespace aegis                # già fatto se hai creato il Secret
kubectl apply -f network-loadbalancer.yaml    # oppure network-nodeport.yaml
kubectl apply -f aegis.yaml
```

L'ordine conta: il file di rete crea il Service e il ConfigMap letti dal Pod all'avvio. Segui l'avvio:

```bash
kubectl -n aegis get pods -w
```

Il Pod passa da `Init:0/4` a `Running` con `7/7` contenitori in uno o due minuti (il primo avvio scarica le immagini).

Verifica l'indirizzo scelto:

```bash
kubectl -n aegis logs deploy/aegis -c net
# indirizzo pubblico: https://192.168.1.240
kubectl -n aegis get svc aegis
```

## 7. Primo accesso

1. **Importa la CA interna.** Scarica `http://<indirizzo>/ca.crt` (con NodePort: `http://<indirizzo>:30080/ca.crt`) e importala nel browser o nel sistema. Confronta l'impronta con quella mostrata dalla CA:
   ```bash
   openssl x509 -in ca.crt -noout -fingerprint -sha256
   ```
2. Apri `https://<indirizzo>/ui/` (con NodePort: `https://<indirizzo>:30443/ui/`).
3. Completa la **procedura guidata**: database incluso o esistente, chiave del vault, indirizzo pubblico. Le scelte consigliate sono già selezionate e «Salta» le accetta. La procedura è disponibile **solo finché non esiste un'organizzazione**: completala subito, prima di far raggiungere il servizio ad altri.
4. **Registrati**: il primo account diventa amministratore. Servono una password di almeno 12 caratteri e un'app di autenticazione (TOTP) per il secondo fattore.
5. I token dei runner vengono emessi in automatico dal contenitore `init`:
   ```bash
   kubectl -n aegis logs deploy/aegis -c init
   # [enroll] token dei runner emessi per l'organizzazione '…'
   ```

## 8. Gestione

### Cambiare indirizzo o rete

Modifica `PUBLIC_HOST`/`HTTPS_PORT` nel ConfigMap `aegis-network` (o fai cambiare l'indirizzo al bilanciatore) e riavvia il Pod: il certificato si rigenera con i nuovi nomi.

```bash
kubectl -n aegis rollout restart deploy/aegis
```

### Aggiornamento

Cambia il tag dell'immagine in `aegis.yaml` (compare in più punti: `image: &img …` e i riferimenti `*img`; basta sostituire la prima occorrenza) e applica di nuovo. Le migrazioni del database sono automatiche e versionate. Il Deployment usa la strategia `Recreate`: durante l'aggiornamento il servizio è indisponibile per il tempo di riavvio.

```bash
kubectl apply -f aegis.yaml
kubectl -n aegis rollout status deploy/aegis
```

### Backup

I dati stanno nei nove volumi. Per un backup coerente:

```bash
# copia logica del database
kubectl -n aegis exec deploy/aegis -c db -- pg_dump -U aegis aegis > aegis.sql

# backup applicativo (database, dati e chiavi di firma come artefatto separato)
kubectl -n aegis exec deploy/aegis -c aegis -- aegis backup --dest /var/lib/aegis/backups
```

Conserva i volumi `vault`, `signer`, `escrow` e `config` separatamente dal database: senza le chiavi del vault i kubeconfig cifrati non sono leggibili. Se lo storage supporta gli snapshot (Longhorn, Ceph, CSI snapshot) usali in aggiunta.

### Log e stato

```bash
kubectl -n aegis logs deploy/aegis -c aegis --tail=100
kubectl -n aegis logs deploy/aegis -c proxy --tail=100
kubectl -n aegis describe pod -l app.kubernetes.io/name=aegis
```

### Disinstallazione

```bash
kubectl delete namespace aegis
```

Elimina il Pod e i PersistentVolumeClaim. Se la StorageClass ha `reclaimPolicy: Retain` (come `aegis-longhorn`) i volumi restano nello storage e vanno rimossi a mano; con `Delete` spariscono insieme ai dati.

## 9. Sicurezza della configurazione

- Nessun segreto è scritto nei manifest: la password del database viene generata al primo avvio e resta nel volume `config`.
- Il token del ServiceAccount, con il solo permesso di leggere il Service `aegis`, è montato **solo** nel contenitore `net` e non è visibile ai runner.
- I contenitori eliminano tutte le capability; i runner hanno il filesystem radice in sola lettura e una directory temporanea dedicata, 1 CPU e 1 GiB di memoria al massimo.
- I runner condividono il Pod (quindi la rete locale) con il database: eseguono codice delle pipeline, per cui su cluster condivisi limita il traffico con una NetworkPolicy che consenta al Pod solo ciò che serve (ingresso su 80/443, uscita verso DNS e verso i cluster collegati).
- La CA e il certificato sono interni: per un dominio pubblico metti davanti un bilanciatore con certificato pubblico oppure importa la CA sui client.

## 10. Risoluzione dei problemi

| Sintomo | Causa probabile | Cosa fare |
|---|---|---|
| Pod `Pending`, evento «unbound immediate PersistentVolumeClaims» | nessuna StorageClass predefinita o provisioner non funzionante | [sezione 4](#4-storage); `kubectl -n aegis get pvc` e `describe pvc` |
| Pod `Pending` con evento di attach del volume non riuscito | lo storage non riesce a creare o agganciare il volume (repliche non schedulabili, spazio insufficiente) | controlla lo stato del provisioner e lo spazio sui nodi |
| `ImagePullBackOff`, `403 Forbidden` da `ghcr.io` | pacchetto privato senza credenziali valide | [sezione 3](#3-accesso-allimmagine): rendi pubblico il pacchetto o crea il Secret con un token *classic* |
| `ImagePullBackOff` su `postgres` o `nginx` | il cluster non raggiunge Docker Hub | usa un mirror interno e adatta i nomi delle immagini in `aegis.yaml` |
| Service con `EXTERNAL-IP` `<pending>` | nessun bilanciatore attivo o pool di indirizzi esaurito | `kubectl -n metallb-system get pods,ipaddresspools`; oppure usa NodePort |
| `Init:Error` o `Init:CrashLoopBackOff` sul contenitore `net` | nessun indirizzo dal bilanciatore entro circa 6 minuti | leggi `kubectl -n aegis logs deploy/aegis -c net`; imposta `PUBLIC_HOST` in `aegis-network` |
| `net` attende e poi fallisce, oppure l'indirizzo è `https://localhost`-simile o mancante | il file di rete non è stato applicato (nessun Service né `PUBLIC_HOST`) | applica `network-loadbalancer.yaml` o `network-nodeport.yaml`, poi `rollout restart` |
| L'IP assegnato è già usato da un altro dispositivo | l'intervallo del bilanciatore comprende indirizzi occupati | correggi il pool o fissa un IP libero con l'annotazione del bilanciatore, poi `rollout restart` |
| Avviso del browser sul certificato | CA non importata, o indirizzo non incluso nel certificato | importa `ca.crt`; verifica che l'indirizzo usato coincida con quello nel log di `net` |
| La procedura guidata risponde 409 | configurazione già completata o organizzazione già esistente | comportamento previsto; le impostazioni successive si cambiano dalla console |
| `kubectl` non risponde (`no route to host`) | problema di rete tra il computer e il cluster | non dipende da Aegis |

## Limiti

- Un solo Pod: i volumi sono `ReadWriteOnce` e il database è nello stesso Pod, quindi non c'è alta affidabilità. Per un PostgreSQL gestito esternamente scegli «Uno esistente» nella procedura guidata.
- L'immagine è pubblicata solo per amd64.
- L'aggiornamento comporta un breve fermo del servizio.
