# Aegis

Aegis è una piattaforma DevSecOps in container: repository Git, registro OCI, pipeline CI, rilasci su Kubernetes, centro sicurezza, regole di rilascio e audit a prova di manomissione, con un'unica console web, una CLI e una API.

*Aegis is a self-hosted, container-based DevSecOps platform: Git hosting, OCI registry, CI runners, GitOps delivery to Kubernetes, a security centre, policy gates and a tamper-evident audit trail. The console is in Italian; the installation guides are in Italian. Licensed under Apache-2.0.*

Per ogni versione in esercizio la piattaforma risponde a: **quale codice gira, come è stato costruito, chi ne ha autorizzato il rilascio, quali verifiche erano valide in quel momento.**

## Da dove cominciare

| Voglio… | Pagina |
|---|---|
| vedere come funziona | [Video dimostrativo](Video-dimostrativo) |
| installare con Docker | [Installazione con Docker Compose](Installazione-con-Docker-Compose) |
| installare su Kubernetes (LoadBalancer o NodePort) | [Installazione su Kubernetes](Installazione-su-Kubernetes) |
| capire password, token e chiavi | [Configurazione e segreti](Configurazione-e-segreti) |
| distribuire su un cluster | [Collegare un cluster Kubernetes](Collegare-un-cluster-Kubernetes) |
| collegare un assistente AI | [Assistenti AI e MCP](Assistenti-AI-e-MCP) |
| segnalare una vulnerabilità | [Sicurezza](Sicurezza) |

## Funzioni

- **Codice**: repository Git su HTTPS e SSH, esplorazione dei file e delle differenze dal browser, richieste di revisione con approvazioni e segregazione dei compiti.
- **Pipeline**: runner in container separati per codice proposto e codice integrato, un contenitore nuovo per ogni job.
- **Artefatti**: registro OCI compatibile con i client standard, provenienza firmata (attestazioni) e SBOM per ogni immagine.
- **Rilasci**: ambienti di collaudo e produzione, stato desiderato firmato, distribuzione su cluster Kubernetes reali per digest, controllo di drift e ripristino, approvazione a quattro occhi per la produzione.
- **Cybersecurity**: feed di vulnerabilità, ricerca di CVE e impatto sui progetti, analizzatori eseguiti dalla piattaforma, criteri di rilascio e tempi di rientro.
- **Audit**: registro con catena di hash, firmato, verificabile offline; fascicolo di rilascio con prove.
- **Accessi**: ruoli, secondo fattore TOTP, token a scadenza, identità dedicate per gli assistenti AI.
- **Archiviazione**: dati su disco o su S3 con cifratura.

## Architettura in breve

Un reverse proxy TLS (nginx) davanti a un control plane (FastAPI) con PostgreSQL. I runner si collegano al control plane con token dedicati. Le chiavi di firma, il vault e la CA interna stanno in volumi separati. Tutto è distribuito come un'unica immagine più PostgreSQL e nginx.

## Licenza

Apache License 2.0. Il codice è nel repository [danieleghione/aegis](https://github.com/danieleghione/aegis).
