# Sicurezza

## Segnalare una vulnerabilità

Non aprire una issue pubblica. Usa la funzione «Report a vulnerability» nella scheda *Security* del repository GitHub (segnalazione privata). Indica versione, passaggi per riprodurre e impatto. La segnalazione viene presa in carico e il problema corretto prima della divulgazione.

## Versioni supportate

È supportata l'ultima versione pubblicata.

## Modello di sicurezza in sintesi

- Autenticazione con password (Argon2) e secondo fattore TOTP; blocco dopo tentativi errati.
- Ruoli e segregazione dei compiti: chi scrive il codice non lo approva né lo rilascia; la produzione richiede due persone.
- Audit con catena di hash e firma, verificabile offline.
- Segreti: nessuno nelle immagini o nei file di configurazione; vault con cifratura a busta (AES-256-GCM); kubeconfig solo cifrati e in memoria.
- Runner: processo nuovo per ogni job, filesystem in sola lettura, nessun socket Docker, pool separati per codice proposto e integrato.
- Rete: TLS 1.2/1.3, HSTS, CSP, limiti di frequenza su accesso e registrazione.

Vedi anche [Configurazione e segreti](Configurazione-e-segreti).
