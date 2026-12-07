# Trino + Hive Metastore + PostgreSQL stack

Athena-compatible SQL over Hive-partitioned `.json.gz` data living in MinIO.
Trino is the open-source fork that AWS Athena was built on, so any Athena DDL/DML
works here with at most a 1:1 syntax tweak.

## Components

| Component                  | Image                  | Service (ClusterIP)                                  | LB IP        | Notes                                |
|----------------------------|------------------------|------------------------------------------------------|--------------|--------------------------------------|
| PostgreSQL 16              | `postgres:16-alpine`   | `hive-metastore-postgres.apps.svc:5432`              | —            | Backend store for HMS, 5Gi PVC       |
| Hive Metastore (standalone)| `apache/hive:4.0.0`    | `hive-metastore.apps.svc:9083`                       | `10.10.0.231`| Thrift only (no HiveServer2)         |
| Trino coordinator (+worker)| `trinodb/trino:458`    | `trino.apps.svc:8080`                                | `10.10.0.232`| Web UI + JDBC + REST                 |

Total resource footprint (requests / limits):

- CPU requests: ~650m
- Memory requests: ~2.4Gi
- Memory limits: ~4.75Gi
- Storage: 5Gi PVC (postgres only — Trino + HMS use emptyDir)

## Apply

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl apply -k /root/Ice-Kubernetes/manifests/apps/trino/
```

ArgoCD will pick the directory up automatically once the path is registered as
an Application (same pattern as the other apps under `manifests/apps/*`).

Watch boot order — first time only:
1. `hive-metastore-postgres` becomes Ready.
2. `hive-metastore` `schema-init` initContainer runs `schematool -initSchema`.
3. `hive-metastore` main container starts; Thrift on :9083.
4. `trino` becomes Ready.

## Connect

Web UI: <http://10.10.0.232:8080> (no auth — homelab).

CLI from inside the cluster:
```bash
kubectl -n apps run -it --rm trino-cli --image=trinodb/trino:458 \
  --restart=Never -- trino --server http://trino.apps.svc.cluster.local:8080
```

JDBC: `jdbc:trino://10.10.0.232:8080/hive`
(no SSL, user can be anything, e.g. `mpauli`).

## Schema + Tables

The Hive connector exposes the catalog as `hive`. Create one schema for the
new partition layout and a separate one (or table) for the legacy 2.8 GB blob.

### 1. Schema

```sql
CREATE SCHEMA IF NOT EXISTS hive.cribl
WITH (location = 's3://cribl-operational-logs/docker-logs/');
```

> URI scheme: this stack uses the **native S3 filesystem** (`fs.native-s3.enabled=true`),
> so always use `s3://` in DDL. The HMS-side config still uses `s3a://` because
> Hadoop's FS registry needs it — Trino translates internally.

### 2. New Hive-partitioned table

Path layout going forward:
```
docker-logs/classification=<X>/source=<Y>/year=<YYYY>/month=<MM>/day=<DD>/hour=<HH>/*.json.gz
```

```sql
CREATE TABLE hive.cribl.docker_logs (
  -- Cribl event payload — JSON Lines, one event per line.
  -- Adjust columns to match what your Cribl pipeline actually emits.
  _time         DOUBLE,
  _raw          VARCHAR,
  host          VARCHAR,
  container     VARCHAR,
  image         VARCHAR,
  message       VARCHAR,
  level         VARCHAR,
  -- Hive partition columns (must come last):
  classification VARCHAR,
  source         VARCHAR,
  year           VARCHAR,
  month          VARCHAR,
  day            VARCHAR,
  hour           VARCHAR
)
WITH (
  partitioned_by   = ARRAY['classification','source','year','month','day','hour'],
  external_location = 's3a://cribl-operational-logs/docker-logs/',
  format = 'JSON'
);
```

> Athena/Trino note: even if the source paths use `s3a://`, the `external_location`
> property accepts both. Switch to `s3://` if you want native-FS speedups.

After creating, register the partitions that already exist on disk:

```sql
-- One-shot full sync (slow on big trees, fine for first time):
CALL hive.system.sync_partition_metadata('cribl', 'docker_logs', 'FULL');

-- Cheap incremental discovery (use this in cron):
CALL hive.system.sync_partition_metadata('cribl', 'docker_logs', 'ADD');
```

Smoke-test query:
```sql
SELECT classification, source, count(*) AS events
FROM hive.cribl.docker_logs
WHERE year = '2026' AND month = '05' AND day = '08'
GROUP BY 1, 2
ORDER BY events DESC;
```

### 3. Legacy table (broken-path data, ~2.8 GB)

Legacy layout (literal Cribl template strings as path components — never
expanded by Cribl, so the values are useless as partitions):
```
docker-logs/${classification}/${C.Time.strftime(_time, '%Y/%m/%d/%H')}/<classification>/<source>/*.json.gz
```

Two viable options. Pick one.

**Option A — single un-partitioned external table** (simplest, slowest):

```sql
CREATE TABLE hive.cribl.cribl_legacy (
  _time     DOUBLE,
  _raw      VARCHAR,
  host      VARCHAR,
  container VARCHAR,
  image     VARCHAR,
  message   VARCHAR,
  level     VARCHAR
)
WITH (
  -- The literal '${classification}' folder. Trino reads everything below
  -- recursively because hive.recursive-directories=true is set in the catalog.
  external_location = 's3a://cribl-operational-logs/docker-logs/$%7Bclassification%7D/',
  format = 'JSON'
);
```

> The path contains `${...}` which is shell-special and URL-special. URL-encode
> `{` as `%7B` and `}` as `%7D` if Trino complains. Some Trino versions accept
> the literal braces — try the un-encoded form first.

**Option B — re-key with `mc cp` first** (recommended): use `mc` against MinIO
to physically move the legacy data into the new `classification=…/source=…/year=…`
layout, then point a single table at it. Half a day of one-off pain, then it
joins the main table. Sketch:

```bash
# from anywhere with `mc` configured against the cribl-minio alias
mc find cribl-minio/cribl-operational-logs/docker-logs/'${classification}' \
   --name '*.json.gz' --print '{}' | \
  while read p; do
    # parse out the embedded YYYY/MM/DD/HH and the trailing classification/source
    # then mc cp to docker-logs/classification=…/source=…/year=…/…
    :
  done
```

If you go with Option A, you will lose the ability to filter on
classification/source/time at planning time — Trino has to read every file.
On 2.8 GB it's still <60 s for a `count(*)`.

## Configuration source-of-truth

- Catalog properties: `trino-config.yaml` → ConfigMap `trino-catalog`
- HMS site config: `hive-metastore-config.yaml` → ConfigMap `hive-metastore-config`
- Credentials: `secrets.yaml` → Secret `trino-stack-secrets` (Postgres + S3)

S3 keys land in Trino as env vars (`S3_ACCESS_KEY` / `S3_SECRET_KEY`) and are
substituted into `hive.properties` via `${ENV:VAR}`. Rotating the secret +
`kubectl rollout restart deploy/trino -n apps` is the rotation path.

## Troubleshooting

- HMS pod CrashLoop with `Schema initialization FAILED`: drop the postgres PVC
  (`kubectl -n apps delete pvc hive-metastore-postgres-data`) and let the
  `schema-init` initContainer recreate the schema.
- Trino logs `Access Denied` against MinIO: verify `S3_ACCESS_KEY` /
  `S3_SECRET_KEY` env on the Trino pod (`kubectl -n apps exec deploy/trino -- env | grep S3_`).
- Trino logs `No FileSystem for scheme: s3a`: rewrite DDL to use `s3://`. The
  native S3 driver only registers itself for the `s3` scheme.
- `Partition metadata not found`: run `CALL hive.system.sync_partition_metadata`
  again — partition discovery is **not** automatic.
