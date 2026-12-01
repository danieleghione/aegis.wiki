# Collegare un cluster Kubernetes e distribuire

Aegis distribuisce le release su cluster Kubernetes a partire da un'unica fonte di verità: lo stato desiderato firmato di ogni ambiente. Questa pagina descrive come collegare un cluster (diverso da quello su cui gira Aegis, oppure lo stesso) e che cosa viene creato.

## Due modi di collegare un cluster

| | `kubernetes` (push dal control plane) | `agent` (pull da un agente) |
|---|---|---|
| Chi parla con l'API del cluster | Aegis, con un kubeconfig custodito nel vault | un agente `aegis agent` vicino al cluster |
| Aegis deve raggiungere l'API del cluster | sì | no |
| Il cluster deve raggiungere Aegis | solo per scaricare le immagini | sì (l'agente chiama Aegis in uscita) |
| Credenziale in Aegis | kubeconfig cifrato nel vault | nessuna: l'agente ha il suo accesso |
| Adatto a | cluster raggiungibili dalla rete di Aegis (LAN, VPN) | cluster isolati, DMZ, reti di clienti |

Entrambi usano lo stesso renderer e lo stesso stato desiderato firmato.

## Collegare un cluster dal browser (driver `kubernetes`)

1. Crea un **ambiente** di tipo Kubernetes (Ambienti → nuovo ambiente) e apri la scheda «Kubernetes».
2. **«Crea l'accesso limitato e salvalo»**: incolla un kubeconfig amministrativo. Aegis lo usa **una sola volta, in memoria**, per creare un account di servizio limitato a un namespace, e salva nel vault solo il kubeconfig limitato. Il kubeconfig amministrativo non viene né salvato né scritto nell'audit. Se l'indirizzo dell'API visibile da Aegis è diverso da quello nel file, indicalo nel campo dedicato.
3. **«Crea le credenziali di pull»**: crea un'identità di servizio con il solo ruolo `puller` (scarica le immagini del progetto, nient'altro), emette un token di 90 giorni e lo salva cifrato.
4. **«Configura i nodi (containerd | k3s)»**: i nodi devono fidarsi della CA interna di Aegis per scaricare le immagini. La procedura crea un DaemonSet temporaneo e privilegiato in `kube-system` che scrive la CA su ogni nodo e riavvia il runtime, poi lo elimina. Richiede che il cluster consenta pod privilegiati in `kube-system`; in alternativa nella sezione «Avanzate» c'è lo script per i nodi.
5. **«Prepara e verifica il cluster»**: controlla connessione, permessi, namespace, credenziali e download dai nodi, con diagnosi.
6. Imposta la **specifica dei workload** dell'ambiente (porta, repliche, Service) e promuovi una release.

Per cluster raggiungibili solo tramite agente: crea un ambiente di tipo `agent`, copia il token «sola sincronizzazione» e avvia `aegis agent` vicino al cluster.

## Che cosa viene creato nel cluster

Per ogni elemento della release (digest + repository):

- un **Deployment** con immagine `<registry>/<repository>@sha256:<digest>` (mai etichette mobili);
- se richiesto, un **Service** (`ClusterIP`, `NodePort` o `LoadBalancer`);
- se configurate le credenziali di registry, il Secret `aegis-registry` e l'`imagePullSecrets` del pod.

Tutti gli oggetti portano le etichette `app.kubernetes.io/managed-by=aegis` e `aegis.io/environment=<id>` e annotazioni che permettono di risalire alla promozione.

**Sicurezza imposta (non configurabile):** `runAsNonRoot`, utente ≥ 1000, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, filesystem radice in sola lettura (con `emptyDir` su `/tmp`), `capabilities.drop: [ALL]`, nessun token del service account nel pod, richieste e limiti di risorse sempre presenti. Aggiornamento `RollingUpdate` con `maxUnavailable: 0`.

Quando una release non contiene più un workload, viene eliminato **solo** ciò che porta le etichette di Aegis per quell'ambiente.

## Specifica dei workload

```json
{"registry": "192.0.2.10:8443",
 "defaults": {"replicas": 2},
 "workloads": {"web": {"port": 8080, "probe_path": "/", "service": "NodePort", "node_port": 30080,
                       "replicas": 2, "env": {"AMBIENTE": "collaudo"},
                       "cpu_request": "50m", "cpu_limit": "500m", "memory_request": "64Mi", "memory_limit": "256Mi"}}}
```

Le variabili d'ambiente **non sono per i segreti**: sono in chiaro nel Deployment. La specifica è validata (chiavi sconosciute, `privileged`, utenti < 1000, nomi non DNS-1123 sono rifiutati) e inclusa nello stato desiderato firmato a ogni promozione.

## Come è protetto il kubeconfig

- Nel database c'è **solo cifrato** (AES-256-GCM con cifratura a busta); la chiave master non è nel database.
- **Write-only**: nessun endpoint restituisce il segreto; log e audit non lo contengono.
- Al caricamento viene validato: vietati `exec`, `auth-provider`, `proxy-url`, percorsi di file e `insecure-skip-tls-verify`; obbligatori server `https` e `certificate-authority-data`.
- In uso, il kubeconfig in chiaro esiste solo in memoria e viene passato a `kubectl` come file anonimo in memoria: mai su disco, mai negli argomenti, mai nell'ambiente.
- Solo i ruoli `operations` e `admin` possono caricare, ruotare, eliminare e provare le credenziali; ogni operazione è registrata in un audit durevole.

## Produzione e quattro occhi

La promozione in produzione richiede l'approvazione di una seconda persona e il codice TOTP di chi autorizza. Collaudo e produzione possono usare lo stesso cluster con namespace diversi.
