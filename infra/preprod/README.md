# infra/preprod/

VPS de pré-prod (hébergeur à confirmer) : machines, pare-feu, IP.

Découpage prévu, 3 VPS au maximum :

| VPS | Services |
|---|---|
| `api-auth` | api-core, auth, base de données |
| `data-ia` | broker MQTT, Kafka, TimescaleDB + pgvector, ingestion, assistant |
| `edge` | portail vétérinaire (plus tard) |

_À faire._
