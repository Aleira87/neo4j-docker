# Neo4j Docker Environment

Ambiente Neo4j professionale tramite Docker Compose.

## Componenti

- Neo4j 5
- Neo4j Browser
- APOC Plugin
- Persistenza dati tramite volumi Docker

## Avvio

```bash
docker compose up -d
```

## Accesso Web

http://localhost:7474

## Credenziali

Username:
neo4j

Password:
super_secure_password

## Arresto

```bash
docker compose down
```

## Variabili .env

| Variabile | Descrizione |
|---|---|
| NEO4J_IMAGE | Immagine Docker |
| NEO4J_CONTAINER_NAME | Nome container |
| NEO4J_HTTP_PORT | Porta Browser |
| NEO4J_BOLT_PORT | Porta Bolt |
| NEO4J_USER | Username |
| NEO4J_PASSWORD | Password |
| NEO4J_HEAP_INITIAL | Heap iniziale |
| NEO4J_HEAP_MAX | Heap massima |
| NEO4J_PAGECACHE | Cache |
| TZ | Timezone |

## Licenza

[MIT License](LICENSE)