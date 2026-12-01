# Installazione con Docker Compose

Aegis gira interamente in container. Questa guida usa l'immagine già pubblicata (`compose.release.yml`): un solo file, nessuno script, nessuna password da scrivere a mano.

## 1. Requisiti

| Elemento | Requisito |
|---|---|
| Sistema | Linux, macOS o Windows con Docker Engine 24+ e Docker Compose v2 |
| Architettura | amd64 |
| Risorse | 2 vCPU, 4 GiB di memoria, 10 GiB di spazio libero |
| Porte | 80 e 443 libere sull'host (o altre, vedi sotto) |

Verifica gli strumenti:

```bash
docker --version
docker compose version
```

## 2. Scaricare il file

```bash
git clone https://github.com/danieleghione/aegis.git
cd aegis
```

Serve solo `compose.release.yml` (più `deploy/nginx.conf`, montato dal proxy). Puoi anche incollare il contenuto del file in Portainer (Stacks → Add stack), Docker Desktop, Synology Container Manager o Unraid.

Se l'immagine `ghcr.io/danieleghione/aegis` è privata, accedi prima al registro con un token GitHub di tipo *classic* con il permesso `read:packages`:

```bash
docker login ghcr.io -u <utente-github>
```

## 3. Impostazioni facoltative

Le variabili si passano nell'ambiente o in un file `.env` accanto a `compose.release.yml`. Tutte hanno un valore predefinito.

| Variabile | Predefinito | Funzione |
|---|---|---|
| `AEGIS_HTTPS_PORT` | `443` | porta HTTPS pubblicata sull'host |
| `AEGIS_HTTP_PORT` | `80` | porta HTTP (solo redirect e scarico della CA) |
| `AEGIS_TLS_NAMES` | `localhost,127.0.0.1` | nomi e IP validi nel certificato interno, separati da virgola |
| `AEGIS_PUBLIC_URL` | `https://localhost` | indirizzo pubblico iniziale (la procedura guidata può cambiarlo) |
| `AEGIS_VERSION` | `1.1.0` | versione dell'immagine |
| `AEGIS_IMAGE` | `ghcr.io/danieleghione/aegis` | repository dell'immagine |
| `AEGIS_TENANT` | vuoto | organizzazione per cui emettere i token dei runner (di norma lasciare vuoto) |

Esempio per un server raggiungibile all'indirizzo `192.168.1.20` con il nome `aegis.example.org`:

```bash
cat > .env <<'EOF'
AEGIS_TLS_NAMES=aegis.example.org,192.168.1.20,localhost
AEGIS_PUBLIC_URL=https://aegis.example.org
EOF
```

I nomi in `AEGIS_TLS_NAMES` devono comprendere quello con cui gli utenti raggiungono il server, altrimenti il browser mostra un avviso sul certificato.

## 4. Avvio

```bash
docker compose -f compose.release.yml up -d
docker compose -f compose.release.yml ps
```

Allo stato `healthy` di `aegis` e `proxy` il servizio è pronto (circa un minuto). Al primo avvio un servizio genera la password del database e la custodisce in un volume interno: non esce mai dai container.

## 5. Primo accesso

1. **Importa la CA interna.** Scarica `http://<host>/ca.crt` e importala nel browser o nel sistema. Confronta l'impronta:
   ```bash
   openssl x509 -in ca.crt -noout -fingerprint -sha256
   ```
2. Apri `https://<host>/ui/`.
3. Completa la **procedura guidata** (database incluso o esistente con prova di connessione, chiave del vault, indirizzo pubblico) oppure premi «Salta» per le scelte consigliate. È disponibile solo finché non esiste un'organizzazione: completala subito.
4. **Registrati**: il primo account diventa amministratore. Servono una password di almeno 12 caratteri e un'app di autenticazione TOTP.
5. I token dei runner sono emessi in automatico dal servizio `init`. Per controllare:
   ```bash
   docker compose -f compose.release.yml logs init
   ```

## 6. Servizi e volumi

| Servizio | Funzione |
|---|---|
| `config-init` | genera la password del database alla prima esecuzione |
| `db` | PostgreSQL 17 |
| `aegis` | control plane (API, console web, worker) |
| `certs` | genera la CA interna e il certificato del server |
| `proxy` | nginx, unico servizio con porte pubblicate |
| `init` | emette i token dei runner |
| `runner-untrusted` (×2), `runner-trusted` | esecuzione delle pipeline, un contenitore nuovo per ogni job |

Volumi: `config`, `pgdata`, `data`, `signer`, `vault`, `escrow`, `ca`, `tls`, `runner-secrets`. Con il progetto Compose `aegis` i nomi reali sono `aegis_<volume>`.

## 7. Gestione

### Stato e log

```bash
docker compose -f compose.release.yml ps
docker compose -f compose.release.yml logs -f aegis
docker compose -f compose.release.yml logs --tail=100 proxy
```

### Aggiornamento

```bash
AEGIS_VERSION=<nuova-versione> docker compose -f compose.release.yml pull
AEGIS_VERSION=<nuova-versione> docker compose -f compose.release.yml up -d
```

Le migrazioni del database sono automatiche e versionate.

### Cambiare porte o nomi del certificato

Modifica `.env` e riesegui `docker compose -f compose.release.yml up -d`. Per rigenerare il certificato con i nuovi nomi:

```bash
docker compose -f compose.release.yml run --rm certs
docker compose -f compose.release.yml restart proxy
```

### Backup

```bash
# backup applicativo: database, dati e chiavi di firma (come artefatto separato)
docker compose -f compose.release.yml exec aegis aegis backup --dest /var/lib/aegis/backups

# copia logica del database
docker compose -f compose.release.yml exec db pg_dump -U aegis aegis > aegis.sql
```

Conserva i volumi `vault`, `signer`, `escrow` e `config` **separatamente** dal database. Senza le chiavi del vault i kubeconfig cifrati non sono più leggibili.

### Arresto e rimozione

```bash
docker compose -f compose.release.yml stop          # ferma, conserva i dati
docker compose -f compose.release.yml down          # rimuove i container, conserva i volumi
docker compose -f compose.release.yml down -v       # rimuove anche i volumi (cancella tutti i dati)
```

### Rotazione della password del database incluso

1. Cambia la password nel database:
   ```bash
   docker compose -f compose.release.yml exec db psql -U aegis -c "ALTER ROLE aegis PASSWORD '<nuova>'"
   ```
2. Scrivi la stessa password nel file del volume `config`:
   ```bash
   docker compose -f compose.release.yml exec -u 0 aegis sh -c "printf %s '<nuova>' > /run/aegis-config/db_password"
   ```
3. Ricrea i servizi che la leggono:
   ```bash
   docker compose -f compose.release.yml up -d --force-recreate aegis init
   ```

## 8. Dietro un proxy o con un certificato pubblico

La CA e il certificato sono interni. Per un dominio pubblico metti davanti un reverse proxy con certificato pubblico che inoltra a `https://<host>:443` (o configura il tuo proxy come termine TLS e adatta `deploy/nginx.conf`), oppure importa la CA su tutti i client. Imposta `AEGIS_PUBLIC_URL` sull'indirizzo che gli utenti digitano.

## 9. Sicurezza

- Nessun segreto è nel file Compose, nelle variabili d'ambiente o nell'immagine.
- I contenitori non hanno privilegi aggiuntivi (`cap_drop: ALL`, `no-new-privileges`); i runner hanno il filesystem radice in sola lettura.
- Non montare mai il socket Docker dell'host nei runner: eseguono codice proposto da altri.
- Se il servizio è raggiungibile da reti non fidate, chiudi la registrazione autonoma dopo aver creato gli utenti (console, sezione Utenti).

## 10. Risoluzione dei problemi

| Sintomo | Cosa fare |
|---|---|
| `aegis` resta `unhealthy` | `docker compose -f compose.release.yml logs aegis db`; controlla lo spazio su disco |
| Porta 443 occupata | imposta `AEGIS_HTTPS_PORT=8443` (e `AEGIS_PUBLIC_URL=https://<host>:8443`) |
| Avviso del browser sul certificato | importa `ca.crt`; aggiungi il nome usato a `AEGIS_TLS_NAMES` e rigenera il certificato |
| `pull access denied` o `unauthorized` | l'immagine è privata: `docker login ghcr.io` con un token con `read:packages` |
| Dopo un cambio di database la pagina non riparte | attendi il riavvio automatico di `aegis` (`docker compose … logs -f aegis`) |
| La procedura guidata risponde 409 | configurazione già completata o organizzazione già creata: è il comportamento previsto |
