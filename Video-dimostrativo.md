# Video

Ci sono due video, entrambi con voce narrante in italiano e allegati alla release `v1.0.0`.

| Video | Durata | Contenuto |
|---|---|---|
| [aegis-guida-kubernetes.mp4](https://github.com/danieleghione/aegis/releases/download/v1.0.0/aegis-guida-kubernetes.mp4) | circa 3 minuti | installazione su Kubernetes e primo avvio |
| [aegis-demo.mp4](https://github.com/danieleghione/aegis/releases/download/v1.0.0/aegis-demo.mp4) | circa 14 minuti | uso della piattaforma dal browser |

## Installazione su Kubernetes e primo avvio

Il video mostra, su un cluster reale, i passi della guida [Installazione su Kubernetes](Installazione-su-Kubernetes): controllo del cluster, download dei manifest, namespace, Service di tipo LoadBalancer, storage, avvio del pod, indirizzo assegnato dal load balancer, certificato della CA interna, procedura guidata, registrazione dell'amministratore e primo accesso. L'esempio usa Longhorn e MetalLB; con altri sistemi i passi sono gli stessi.

## Uso della piattaforma

Il video di dimostrazione (circa 14 minuti e mezzo) mostra l'uso della piattaforma dal browser, registrato su un'installazione reale.

**Scarica o guarda il file:** [aegis-demo.mp4](https://github.com/danieleghione/aegis/releases/download/v1.0.0/aegis-demo.mp4) (allegato alla release `v1.0.0`, 26 MB).

## Che cosa mostra

1. Registrazione dell'amministratore con app di autenticazione.
2. Creazione di un progetto e assegnazione dei ruoli.
3. Codice nel browser, richiesta di revisione e approvazione.
4. Pipeline e artefatti, con la sezione in stile registro.
5. Centro Cybersecurity: feed delle vulnerabilità, ricerca di una CVE e impatto, analizzatore eseguito in automatico, criteri di produzione.
6. Collegamento di un cluster Kubernetes reale, rilascio di collaudo e verifica del servizio.
7. Ambiente di produzione sullo stesso cluster, con approvazione a quattro occhi.
8. Audit e fascicolo di rilascio.
9. Assistente AI collegato tramite MCP.

Per riprodurre gli stessi passi installa Aegis con una delle guide: [Docker Compose](Installazione-con-Docker-Compose) o [Kubernetes](Installazione-su-Kubernetes).
