# Assistenti AI e MCP

Un assistente AI (qualunque client che supporta il protocollo MCP) non usa l'account della persona: ha una **identità propria**, solo i ruoli scelti, un token a scadenza, un proprietario umano responsabile e un audit a suo nome. Parla con la piattaforma tramite `POST /mcp` (MCP «streamable HTTP», JSON-RPC 2.0). Ogni strumento MCP è un involucro di una chiamata alla API normale, fatta con lo stesso token: permessi, segregazione dei compiti, policy e audit sono quelli di sempre.

## Creare un assistente (dal browser)

1. Console → **Assistente AI** → «Nuovo assistente».
2. Scegli nome, tipo di client, progetto (o tutti quelli a cui hai accesso), durata del token (7, 30 o 90 giorni) e i ruoli da delegare. Puoi delegare solo ruoli che hai tu; amministratore e firmatario non si delegano mai.
3. Il token compare **una sola volta**: copialo. Se lo perdi, genera un token nuovo (il vecchio smette di funzionare).
4. Scarica il certificato della piattaforma sul computer dove gira il client e aggiungi il server MCP alla sua configurazione:
   ```json
   {"mcpServers": {"aegis": {"type": "http", "url": "https://<host>/mcp",
                             "headers": {"Authorization": "Bearer <token>"}}}}
   ```
   Se il client non si fida del certificato interno, indica il file `ca.crt` come autorità attendibile (per esempio con `NODE_EXTRA_CA_CERTS` o `SSL_CERT_FILE`).

## Regole

- Un assistente non può approvare ciò che scrive, né autorizzare una promozione in produzione (serve il codice a 6 cifre della persona).
- Ogni azione è registrata a nome dell'assistente e del proprietario.
- La revoca è immediata dalla console.
- La piattaforma non usa né vede gli account esterni del client (abbonamenti o chiavi API).
