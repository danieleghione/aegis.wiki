# Configurazione e segreti

Aegis non richiede di scrivere password o chiavi nei file di configurazione. Questa pagina descrive cosa viene generato, dove si trova e come cambiarlo.

## Procedura guidata di prima configurazione

Alla prima apertura di un'installazione nuova la console mostra una procedura guidata in tre passi. Ogni passo ha già la scelta consigliata; «Salta» le accetta tutte.

| Passo | Scelte | Dove finisce |
|---|---|---|
| Database | **Incluso** (PostgreSQL parte con Aegis, password generata) oppure **esistente**: indirizzo, porta, nome, utente, password, modalità SSL, con «Prova la connessione» (verifica versione ≥ 14 e permesso di creare tabelle) | la password di un database esistente è in un file `0600` nel volume `config` |
| Chiave del vault | **Automatica** (creata da Aegis nel volume `vault`), **generata e mostrata una sola volta**, oppure **incollata** (base64 di 32 byte) | file `0600` nel volume `config` (se non automatica) |
| Indirizzo pubblico | l'indirizzo con cui gli utenti raggiungono Aegis (compare nei link delle notifiche) | `settings.json` nel volume `config` |

Se la scelta richiede un riavvio (database esistente, chiave del vault, nuovo indirizzo) Aegis si riavvia da solo e la pagina riprende alla registrazione.

**La procedura funziona una sola volta.** Quando è completata, saltata, oppure esiste già un'organizzazione, gli endpoint `/v1/setup/*` rispondono `409`. Fino alla prima registrazione chiunque raggiunga la pagina può configurare il servizio: è lo stesso modello di fiducia del «primo account = amministratore». Completala subito dopo l'avvio, prima di esporre il servizio.

La procedura è disponibile solo quando è impostata la variabile `AEGIS_CONFIG_DIR` (il `compose.release.yml` e i manifest Kubernetes la impostano).

## Automazione

Gli stessi passi sono chiamate HTTP senza autenticazione, valide finché la configurazione non è completata (schema in `/docs`):

| Metodo e percorso | Funzione |
|---|---|
| `GET /v1/setup/status` | stato e opzioni |
| `POST /v1/setup/test-db` | prova una connessione a un database esistente |
| `POST /v1/setup/apply` | applica le scelte |
| `POST /v1/setup/skip` | accetta le impostazioni consigliate |

```bash
curl -ks -X POST https://<host>/v1/setup/apply -H 'Content-Type: application/json' -d '{
  "db": {"host":"pg.example.org","port":5432,"user":"aegis","name":"aegis","password":"…","sslmode":"verify-full"},
  "vault": "auto",
  "public_url": "https://aegis.example.org"
}'
```

## Chi ha bisogno di quale segreto

| Segreto | Come nasce | Dove sta |
|---|---|---|
| Password del database incluso | generata al primo avvio (32 caratteri casuali) | volume `config`, montato da database, `init` e Aegis |
| Password di un database esistente | inserita nella procedura guidata | volume `config`, file `0600`, solo Aegis |
| Chiave master del vault | automatica, generata o incollata | volume `vault` oppure file `0600` nel volume `config` |
| Chiavi di firma | create al primo avvio | volume `signer` |
| CA interna e certificato del server | creati al primo avvio | volumi `ca` e `tls` |
| Token dei runner | emessi dal servizio `init` | volume `runner-secrets` |
| Utenti e password della piattaforma | si registrano dalla console | database (hash Argon2) |
| Token di assistenti, connettori, kubeconfig dei cluster | si creano dalla console | cifrati nel database |

## Variabili d'ambiente dell'applicazione

Per installazioni personalizzate (per esempio con manifest propri) l'applicazione legge:

| Variabile | Funzione |
|---|---|
| `AEGIS_DSN` / `AEGIS_DSN_FILE` | stringa di connessione completa al database (o file che la contiene) |
| `AEGIS_DB_HOST`, `AEGIS_DB_PORT`, `AEGIS_DB_USER`, `AEGIS_DB_NAME`, `AEGIS_DB_SSLMODE` | parametri del database |
| `AEGIS_DB_PASSWORD_FILE` | file con la password del database |
| `AEGIS_VAULT_MASTER_KEY` / `AEGIS_VAULT_MASTER_KEY_FILE` | chiave master del vault (base64, 32 byte) |
| `AEGIS_CONFIG_DIR` | cartella delle scelte della procedura guidata (abilita la procedura) |
| `AEGIS_BASE_URL` | indirizzo pubblico |
| `AEGIS_TLS_NAMES` | nomi del certificato interno (anche per l'avviso nella procedura guidata) |
| `AEGIS_REGISTRY_HOST` | `host[:porta]` con cui i cluster scaricano le immagini (predefinito: host dell'indirizzo pubblico) |
| `AEGIS_DATA`, `AEGIS_SIGNER_DIR`, `AEGIS_ESCROW_DIR`, `AEGIS_VAULT_DIR` | percorsi dei dati |

Ordine di precedenza per il database: scelta della procedura guidata (database esistente) → `AEGIS_DSN`/`AEGIS_DSN_FILE` → `AEGIS_DB_*` con il file della password → valore di sviluppo.

## Registrazione e profili

- Il primo account di un'organizzazione diventa amministratore (assegnato alla conferma del codice TOTP).
- La registrazione mostra QR code e chiave per un'app TOTP; l'account resta inattivo finché non si conferma il primo codice.
- Gli altri utenti scelgono il profilo in registrazione: `developer`, `reviewer`, `release_manager`, `security`, `operations`, `auditor`, `signer`. Il ruolo `admin` lo assegna solo un amministratore.
- Un amministratore può chiudere la registrazione autonoma dalla console.

## Backup e ripristino

### Dalla console

**Sistema → Backup e ripristino → Esegui un backup ora.** Prima di avviarlo si sceglie dove salvarlo:

| Destinazione | Cosa succede |
|---|---|
| Solo su questo sistema | il backup resta nel volume dei dati e si scarica dalla tabella |
| S3 configurato sul sistema | oltre alla copia locale, i file vengono copiati sull'S3 collegato in **Sistema → Archiviazione** |
| Un altro S3 | si indicano indirizzo, bucket, chiavi (e la CA se è interna); la connessione viene verificata prima del backup e i dati inseriti **non vengono salvati** |

Un backup è composto da cinque file:

| File | Contenuto | Sull'S3 |
|---|---|---|
| `db.dump` | database | sì, cifrato prima dell'invio |
| `data.tar.gz` | repository, artefatti, prove, registro dell'audit | sì, cifrato prima dell'invio |
| `MANIFEST.json` | versione e impronte dei file | sì, cifrato prima dell'invio |
| `signer-keys.tar.gz` | chiavi di firma | **mai** |
| `vault-keys.tar.gz` | chiavi del vault | **mai** |

Le due chiavi restano fuori dall'S3 per costruzione: sull'S3 i file sono cifrati con la chiave del vault, quindi copiarvi anche la chiave del vault la renderebbe inutile proprio quando serve. Conservale in un posto separato.

Ogni file si scarica dalla tabella con il pulsante col suo nome. Per le chiavi (🔑) serve il codice a 6 cifre dell'app di autenticazione. Il link di download vale 90 secondi e ogni scarico è registrato nell'audit.

La **prova di ripristino** ricostruisce tutto in un database e in una cartella isolati, verifica riferimenti, firme, catena dell'audit e artefatti, poi elimina la copia.

### Da riga di comando

```bash
aegis backup --dest <cartella>
aegis restore <cartella> --db <database-di-prova> --data <cartella-dati>
```

Il ripristino convalida riferimenti, firme, catena di audit e digest in un database isolato. Le chiavi di firma sono un artefatto separato (`0600`): custodiscile altrove.
