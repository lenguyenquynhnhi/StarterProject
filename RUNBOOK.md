# RUNBOOK — DevOpsLab (Core Catalogue API)

**Who this is for:** a teammate who did not build this, at 3 a.m., alone.
**The test:** they bring the service back using only this file — without calling the author.
**Last drill:** 2026-12-24 (Card A: `db-down`) · recovered in **01:30** (`90 s`) by MH24 Demo Responder (no `inject.sh heal`)

> **How to write a step.** One command to copy, then what you must see.
> Commands are for Staging. For Production replace `staging` by `production`, `8081` by `8082`,
> and `ASPNETCORE_ENVIRONMENT` by `Production`.

---

## 1. People

| Role | Who | How to reach them at night |
|---|---|---|
| On call this week | Incident Commander (MH24 team rotation) | Telegram group `-1001797288613` |
| Backup | Communications Lead | Telegram group `-1001797288613` |
| Knows the database | Team Backend Lead | Telegram group `-1001797288613` |
| Instructor (last resort) | Course Instructor | MS Teams / course channel |

**Passwords are not in this file.** They are in: the host `.env` file (git-ignored) and GitHub Environment Secrets — only repository maintainers and the on-call operator have access.

## 2. System map

```
user ──▶ devopslab-staging-proxy-1 (:8081) ──▶ devopslab-staging-api-blue-1  ─┐
                    the ONE active colour       devopslab-staging-api-green-1 ─┴─▶ devopslab-staging-sqlserver-1
                                                       │ /metrics
                       devopslab-observability-prometheus-1 ──▶ …-alertmanager-1 ──▶ Telegram (-1001797288613)
another machine: uptime-kuma (:3001) ──▶ http://<host>:8081/healthz/ready ──▶ Telegram (-1001797288613)
```

| Thing | Name | Where |
|---|---|---|
| Staging / Production door | Nginx proxy | `http://<host>:8081` / `:8082` |
| Containers | `devopslab-staging-api-blue-1`, `…-green-1`, `…-proxy-1`, `…-sqlserver-1` | Docker on Staging host |
| Dashboard | Grafana Golden Signals | `http://localhost:3000` (Prometheus `:9090`, Alertmanager `:9093`) |
| Alert channel | Telegram supergroup | `chat_id: -1001797288613` (`@ctphu_mh24_bot`) |
| External checker | Uptime Kuma | **Separate machine** in class/production (`:3001` local in demo) |

## 3. The first three minutes

Before anything else, in Git Bash on the Staging host:

```bash
cd <repository folder>
export MSSQL_SA_PASSWORD='<see section 1>' API_PORT=8081 ASPNETCORE_ENVIRONMENT=Staging
```

1. Write in Telegram (`-1001797288613`): *"Looking at it — <name>, <time>."*
2. `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8081/healthz/ready`

   | Answer | It means | Go to |
   |---|---|---|
   | `200` | Door, application and database are fine. If users complain, the fault is in the code | 5.2 |
   | `503` | The application answers, and says it cannot use the database | 5.4, row `503` |
   | `502` or `504` | The proxy lives; the active colour does not answer it | 5.4, row `502` |
   | `000` | Nobody at the door: proxy or the whole machine | 5.4, row `000` |

3. `bash scripts/bluegreen.sh status staging`

   | You see | It means | Go to |
   |---|---|---|
   | One colour bad, one good | The fault is in that colour — version or configuration | 4.2 Roll back |
   | Both bad | The fault is in something they **share**: the database | 5.4, row `503`. Rolling back will not help |

## 4. How to …

### 4.1 Read the logs, and follow one request by its correlation ID

```bash
bash scripts/logs.sh staging --status 5xx --since 10m        # which requests fail, and since when
bash scripts/logs.sh staging --id <correlationId>            # every line of one of them: the cause is in `exception`
```

### 4.2 Roll back

```bash
bash scripts/bluegreen.sh status staging                     # the standby must be running, READY 200
bash scripts/bluegreen.sh switch staging <standby>
```

You must see `OK    all traffic on http://localhost:8081 now goes to <standby>`.
Roll back does **not** help when both colours are bad (database), or when the proxy is down.

### 4.3 Look into a container that has no shell

`docker exec … sh` fails: the image has no shell. Instead:

```bash
C=devopslab-staging-api-blue-1
docker logs --tail 50 $C
docker inspect --format '{{.State.Status}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}} restarts={{.RestartCount}}' $C
docker top $C
docker cp $C:/app/appsettings.json -  | tar -xO
# the connection string it was given, with the password hidden:
docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' $C | grep ConnectionStrings | sed -E 's/(Password=)[^;]*/\1***/'
# a toolbox that borrows its network:
docker run --rm --network container:$C curlimages/curl -s -m 5 http://localhost:8080/healthz/ready
docker run --rm --network container:$C curlimages/curl -v -m 5 telnet://sqlserver:1433
```

### 4.4 Silence an alert (planned work only — always with an end and a reason)

```bash
bash scripts/observability.sh silence staging 30m "database maintenance"
bash scripts/observability.sh alerts
```

## 5. One section per alert

### 5.1 ServiceDown — no colour answers Prometheus

| # | Do | You must see | If not |
|---|---|---|---|
| 1 | `docker ps -a --filter name=devopslab-staging --format '{{.Names}}  {{.Status}}'` | Which containers are `Exited` | All `Up` → check observability network: `bash scripts/observability.sh status` |
| 2 | `docker start devopslab-staging-sqlserver-1` (if down), then `docker start devopslab-staging-api-blue-1 devopslab-staging-api-green-1` | Both `Up` | Exits again → `docker logs --tail 50 …` |
| 3 | `bash scripts/bluegreen.sh status staging` — repeat until READY is `200` | `200`, within about a minute | 4.3 |
| 4 | `bash scripts/bluegreen.sh switch staging <the ACTIVE colour>` — yes, to itself | `OK    all traffic …` | |

*Why step 4:* a restarted container may have a new IP address; Nginx looked up the old one when it loaded its configuration. `switch` makes it look again.

### 5.2 HighErrorRate

**It means:** more than 5% of `/api` requests have been answered 5xx for a minute.

| # | Do | You must see | If not |
|---|---|---|---|
| 1 | `bash scripts/bluegreen.sh status staging` | One line `ACTIVE`, one line `standby`; the standby is `running` with READY `200` | Standby not ready → step 4 |
| 2 | `bash scripts/bluegreen.sh switch staging <the standby colour>` | `OK    all traffic on http://localhost:8081 now goes to <colour>` | `is not ready` → step 4 |
| 3 | `for i in 1 2 3 4 5; do curl -s -o /dev/null -w '%{http_code} ' http://localhost:8081/api/products; done` | `200 200 200 200 200` — **users are served again. Write it in the channel, with the time.** | Still 5xx → step 4 |
| 4 | `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8081/healthz/ready` | `200` → the fault is in the code of both versions: 4.1, find one failing request | `503` → the database: 5.4 |

Only now look for the cause (4.1). Mitigate first.

### 5.3 HighLatencyP95

| # | Do | You must see | If not |
|---|---|---|---|
| 1 | Dashboard, row 2: since when? Row 3: which colour, CPU, memory, requests in progress | The minute it began | |
| 2 | Began with a release → 4.2 Roll back | p95 falls within 5 minutes (the rule looks at 5 minutes) | |
| 3 | No release: `docker stats --no-stream` | Which container is at its limit | Forgotten load test: `docker ps \| grep k6` |

### 5.4 External check says DOWN

| `healthz/ready` answers | Do | You must see |
|---|---|---|
| `503` (or `000` timeout on BOTH colours) | `docker ps -a --filter name=devopslab-staging-sqlserver` → `Exited`? `docker start devopslab-staging-sqlserver-1`, then poll until healthy: `for i in $(seq 1 30); do st=$(docker inspect --format '{{.State.Health.Status}}' devopslab-staging-sqlserver-1); echo "$st"; [ "$st" = "healthy" ] && break; sleep 3; done` | `healthy` within ~1 min, then verify **both** endpoints return `200`: `curl -s -o /dev/null -w 'ready=%{http_code}\n' http://localhost:8081/healthz/ready && curl -s -o /dev/null -w 'products=%{http_code}\n' http://localhost:8081/api/products` |
| `503`, database healthy, one colour only | Wrong configuration (e.g. bad connection string) in that colour: 4.2 Roll back | `200` |
| `502` / `504` | 4.2 Roll back. The standby is not running either → 5.1 | `200` |
| `000`, on the host too | `docker start devopslab-staging-proxy-1` | `200`. Exits again with `host not found in upstream`? Start its colour first (5.1) |
| `000` from outside, `200` on the host | Network or firewall between the two machines, not the service | — |

## 6. When it is over

- [ ] The RESOLVED / UP message arrived in Telegram (`-1001797288613`)
- [ ] Times written down: broken · alert · someone looked · recovered
- [ ] What this file did not say is now in this file
- [ ] A postmortem is planned (Session 14)

### Drill Log

| Date | Card | Detected (s) | Recovered (s) | Gap repaired |
|---|---|---|---|---|
| 2026-12-24 | Card A (`db-down`) | 56 s (Layer 2 Uptime Kuma in Step 7) | 90 s (`01:30`) | Added `000` timeout note, explicit `docker inspect` health-wait loop, and dual `/healthz/ready` + `/api/products` verification in Section 5.4 |
