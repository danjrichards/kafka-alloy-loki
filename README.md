# kafka-alloy-loki

A local Loki, Alloy and Grafana stack for exploring Confluent Cloud audit logs.

Grafana Alloy consumes audit log events (CloudEvents JSON) from the Confluent Cloud audit log Kafka topic and pushes them to Loki. Grafana is pre-provisioned with Loki as its default data source.

```
Confluent Cloud audit log topic --> Alloy --> Loki --> Grafana
```

## Prerequisites

- Docker with Docker Compose
- The audit log cluster details for your Confluent Cloud organization (`confluent audit-log describe`)
- An API key and secret with read access to the audit log topic

## Setup

1. Copy the example environment file:

   ```sh
   cp .env.local.example .env.local
   ```

2. Fill in `.env.local`:

   | Variable | Description |
   | --- | --- |
   | `AUDIT_ENVIRONMENT` | Audit log environment ID (`env-...`) |
   | `AUDIT_CLUSTER` | Audit log cluster ID (`lkc-...`) |
   | `AUDIT_BOOTSTRAP` | Bootstrap server, `host:9092` |
   | `AUDIT_TOPIC` | Topic name (default `confluent-audit-log-events`) |
   | `AUDIT_KEY` / `AUDIT_SECRET` | API key and secret with read access to the topic |

   `.env.local` is git-ignored. Don't commit credentials.

3. Start the stack:

   ```sh
   docker compose up -d
   ```

## Services

| Service | URL | Notes |
| --- | --- | --- |
| Grafana | http://localhost:3000 | Anonymous access with the Admin role, no login |
| Loki | http://localhost:3100 | Push and query API |
| Alloy UI | http://localhost:12345 | Pipeline status and debugging |

Grafana's anonymous Admin access is meant for local use only. Don't expose this stack on a shared network.

## Querying

In Grafana, open **Explore**, select the **Loki** data source and try:

```logql
{job="confluent-audit-log"}
{job="confluent-audit-log", status="FAILURE"}
{job="confluent-audit-log", service_name=~".*kafka.*"} | json | data_resourceName != ""
```

To show everything for one cluster, match the end of `service_name` with the cluster ID. Label regexes are fully anchored and use RE2 syntax, so use `.*` (not a bare `*`) as the prefix:

```logql
{service_name=~".*lkc-rrgqg29"}
```

![Grafana Explore showing audit logs filtered to a single cluster ID](docs/explore-cluster-filter.png)

Alloy promotes these low-cardinality fields to labels. Everything else stays in the JSON log line, so use `| json` to filter on it.

| Label | Source field |
| --- | --- |
| `service_name` | `data.serviceName` |
| `method_name` | `data.methodName` |
| `event_type` | `type` |
| `status` | `data.authenticationInfo.result` |

## Layout

```
docker-compose.yml                         Loki, Alloy and Grafana services
alloy/config.alloy                         Kafka source, JSON label extraction, Loki writer
loki/loki.yaml                             Single-node Loki with filesystem storage
grafana/provisioning/datasources/loki.yaml Loki data source
.env.local.example                         Template for credentials and cluster settings
```

## Notes

- **Historical replay:** Alloy joins consumer group `alloy-audit-log-v2` and reads the topic from its oldest offset, which is about 7 days of history. Events use their original timestamps (`use_incoming_timestamp`), so they arrive far out of order. `loki/loki.yaml` allows this with `reject_old_samples: false` and `max_chunk_age: 720h`. That is fine locally but not a production setting.
- **Re-ingesting:** To replay from the start, change `group_id` in `alloy/config.alloy`. Clear the Loki volume if you don't want duplicates.
- **Data persistence:** Data lives in the `loki-data`, `alloy-data` and `grafana-data` Docker volumes. To wipe everything, run `docker compose down -v`.

## Troubleshooting

- **No data in Grafana:** Check the Alloy UI at http://localhost:12345 for errors on `loki.source.kafka.audit`, and run `docker compose logs alloy`.
- **Authentication errors:** Confirm the API key and secret in `.env.local` can read the audit log topic and that `AUDIT_BOOTSTRAP` is correct.
