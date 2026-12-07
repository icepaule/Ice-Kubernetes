# Apache Superset — Trino front-end

Web BI / SQL Lab on top of the existing Trino + Hive Metastore stack
(`manifests/apps/trino/`). Pure homelab, no auth in front, no TLS.

## Components

| Component        | Image                   | Service (ClusterIP)                                | LB IP        | Notes                                |
|------------------|-------------------------|----------------------------------------------------|--------------|--------------------------------------|
| PostgreSQL 16    | `postgres:16-alpine`    | `superset-postgres.apps.svc:5432`                  | —            | Superset metadata, 5Gi PVC           |
| Redis 7          | `redis:7-alpine`        | `superset-redis.apps.svc:6379`                     | —            | Celery broker + cache, no PVC        |
| Superset web     | `apache/superset:4.1.1` | `superset.apps.svc:8088`                           | `10.10.0.253`| gunicorn 4 workers                   |
| Superset worker  | `apache/superset:4.1.1` | —                                                  | —            | Celery worker (1 replica)            |
| Superset beat    | `apache/superset:4.1.1` | —                                                  | —            | Celery scheduler (1 replica)         |
| Init Job         | `apache/superset:4.1.1` | —                                                  | —            | One-shot DB upgrade + admin + Trino  |

Total resource footprint (requests / limits):

- CPU requests: ~525m
- Memory requests: ~2.1Gi
- Memory limits: ~5Gi
- Storage: 5Gi PVC (postgres only)

## Apply

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl apply -k /root/Ice-Kubernetes/manifests/apps/superset/
```

ArgoCD picks up the directory automatically once registered as an Application
under `manifests/apps/*` (same pattern as the trino stack).

Boot order — first time only:
1. `superset-postgres` becomes Ready.
2. `superset-redis` becomes Ready.
3. `superset-init` Job runs `db upgrade` + `fab create-admin` + `init` +
   `set-database-uri 'Trino (MinIO)'`. Watch: `kubectl -n apps logs job/superset-init -f`.
4. `superset` web Deployment becomes Ready.
5. `superset-worker` and `superset-beat` come up.

The Job is idempotent — re-runs after a metadata wipe just re-apply.

## Connect

Web UI: <http://10.10.0.253:8088>
Login: `mpauli` / `blabla`

The init Job pre-registers Trino as a Database called **"Trino (MinIO)"**
pointing at `trino://superset@trino.apps.svc.cluster.local:8080/hive`. If for
some reason it didn't (Job failed, Trino was down at init time, etc.), add it
manually in the UI:

- **Settings → Database Connections → + Database**
- DBMS: **Trino**
- SQLAlchemy URI: `trino://superset@trino.apps.svc.cluster.local:8080/hive`
- Test → Connect.

The user-part (`superset`) is whatever ends up in the `X-Trino-User` header —
Trino accepts any value because there's no auth on the catalog.

## Datasets / SQL Lab quickstart

In **SQL Lab**, pick **Trino (MinIO)**, database **hive**, schema **cribl**.
The two existing tables map straight in:

```sql
-- Hive-partitioned, current pipeline, ~923k rows.
SELECT classification, source, count(*) AS events
FROM hive.cribl.cribl_logs
WHERE year = '2026' AND month = '05'
GROUP BY 1, 2
ORDER BY events DESC
LIMIT 50;

-- Legacy un-partitioned blob, ~30M rows. Full scan, expect ~30-90s.
SELECT date_trunc('day', from_unixtime(_time)) AS d, count(*) AS events
FROM hive.cribl.cribl_legacy
GROUP BY 1
ORDER BY 1 DESC
LIMIT 30;
```

Promote either query result to a Dataset via **Explore** → **Save as Dataset**,
or pre-create them in **Datasets → + Dataset**:

| Database         | Schema | Table          |
|------------------|--------|----------------|
| Trino (MinIO)    | cribl  | cribl_logs     |
| Trino (MinIO)    | cribl  | cribl_legacy   |

`cribl_logs` is the table you'll use day-to-day — it has the partition columns
exposed (`classification`, `source`, `year`, `month`, `day`, `hour`), which
Superset's **Time grain** + filter pickers map onto cleanly.

## Configuration source-of-truth

- Superset config: `superset-config.yaml` → ConfigMap `superset-config`,
  mounted at `/app/pythonpath/superset_config.py` on every pod.
- Credentials: `secrets.yaml` → Secret `superset-secrets` (Flask SECRET_KEY,
  Postgres, Redis, admin password). All envFrom on every pod.

Rotating `SUPERSET_SECRET_KEY` invalidates every session — no big deal in a
single-user homelab. After rotating: `kubectl -n apps rollout restart
deploy/superset deploy/superset-worker deploy/superset-beat`.

## Troubleshooting

- **"No module named 'trino'" / `ModuleNotFoundError: sqlalchemy_trino`**:
  the `apache/superset:4.1.1` image bundles the `trino` and `sqlalchemy-trino`
  drivers in its default extras, so this should not happen on this tag. If a
  future bump drops them, the workaround is to add an init container that
  pip-installs the drivers into a shared `emptyDir` mounted at `/app/.local`
  on the main container — Python finds them via the user-site path:

  ```yaml
  initContainers:
  - name: install-trino
    image: apache/superset:4.1.1
    command: ["sh","-c","pip install --user --no-cache-dir trino sqlalchemy-trino"]
    env:
    - name: PYTHONUSERBASE
      value: /app/.local
    volumeMounts:
    - name: pylocal
      mountPath: /app/.local
  ```
  …and add the same `pylocal` volumeMount on the main, worker, beat and init
  containers. Mirror the env var (`PYTHONUSERBASE=/app/.local`) on all four.

- **Init Job stuck in `Error` / `BackoffLimitExceeded`**:
  `kubectl -n apps logs job/superset-init`. Most likely cause is Postgres
  not yet up — the Job already waits 120s on TCP, but a slow first-boot can
  exceed that. Delete and re-apply: `kubectl -n apps delete job superset-init &&
  kubectl apply -k .`.

- **`set-database-uri` failed but the rest succeeded**: just add Trino in the
  UI as described above. The CLI is a convenience, not a hard requirement.

- **Trino test-connection times out from Superset**: confirm Trino is up
  (`kubectl -n apps get pods -l app.kubernetes.io/name=trino`) and that the
  Service resolves: `kubectl -n apps run -it --rm dnscheck --image=busybox --restart=Never -- nslookup trino.apps.svc.cluster.local`.

- **Web UI shows "An unknown error has occurred" on every dashboard**: usually
  a stale `SUPERSET_SECRET_KEY` rotation that didn't propagate to all pods.
  `kubectl -n apps rollout restart deploy/superset deploy/superset-worker deploy/superset-beat`.

- **Charts spin forever, never render**: check the worker. If the worker is
  not connected to Redis you'll see Celery `ConnectionError` in its logs —
  verify `REDIS_PASSWORD` matches between `superset-secrets` and the Redis pod
  startup args (the secret feeds both via env, so a desync only happens after
  manual `kubectl edit`).
