# Service Level Objectives — DevOpsLab (Core Catalogue API)

**Service:** Production API, as the user sees it · **Window:** 30 days, rolling
**Published:** 2026-12-24 · **Agreed by:** MH24 Course Demo Team · **Review:** after every postmortem

## 1. The promise

| # | SLI — what we measure | SLO — what we promise | Error budget (30 days) |
|---|---|---|---|
| 1 | **Availability** — share of `/api` requests not answered 5xx | **99.0 %** | **1.0 %** of requests = **7 h 12 min** (432 min) of total outage |
| 2 | **Latency** — share of `/api` requests answered in under 512 ms | **95.0 %** | **5.0 %** of requests |
| 3 | **Core Catalogue** — share of `/api/products` requests answered without a 5xx **and** in under 256 ms | **99.0 %** | **1.0 %** of requests (`le="0.256"`, stricter than 300 ms target) |

A 4xx is **not** a failure: the service answered correctly that the request was wrong.

## 2. Why these numbers

**Why not higher (what would it cost, what do we have in the way of people at night)?**

At **99.99 %**, the entire monthly error budget is only **4.3 minutes**. In our Session 13 live fault tests on Staging, automated detection alone took:
- `errors` (with traffic) → Layer 1 `HighErrorRate`: **70 s**
- `db-down` (no traffic) → Layer 2 Uptime Kuma: **56 s**
- `app-down` → Layer 1 `ServiceDown`: **39 s** / Layer 2 Uptime Kuma: **43 s**

With a small student/demo team and no 24/7 follow-the-sun on-call rotation, a single incident takes several minutes just for someone to open their laptop and execute the runbook. One outage would burn the entire 99.99 % budget for the month. **99.0 %** (432 minutes/month) is realistic, defensible, and leaves room to ship safely.

**Why not lower (what would the user notice)?**

At **95.0 %** availability, the shop could be broken for **36 hours** every month — users would abandon the site and stop trusting deployments. **99.0 %** keeps outages visible and bounded while keeping release velocity healthy.

## 3. The queries

```promql
# 1. Availability
sum(increase(http_requests_received_total{environment="production",endpoint=~"/api.*",code!~"5.."}[30d]))
/
sum(increase(http_requests_received_total{environment="production",endpoint=~"/api.*"}[30d]))

# 2. Latency (under 512 ms)
sum(increase(http_request_duration_seconds_bucket{environment="production",endpoint=~"/api.*",le="0.512"}[30d]))
/
sum(increase(http_request_duration_seconds_count{environment="production",endpoint=~"/api.*"}[30d]))

# 3. Core Catalogue (under 256 ms and non-5xx)
sum(increase(http_request_duration_seconds_bucket{environment="production",endpoint="/api/products",code!~"5..",le="0.256"}[30d]))
/
sum(increase(http_request_duration_seconds_count{environment="production",endpoint="/api/products"}[30d]))
```

What these cannot see: requests that never reached the application (proxy or machine down).
For that, read the uptime percentage in the external checker (Uptime Kuma).

## 4. What we do with the budget

| Budget spent | We |
|---|---|
| under 50% | Release freely — the budget is there to be used |
| 50% – 100% | Small releases, one at a time, someone watching the dashboard |
| **exhausted** | **Stop feature releases.** Only reliability work until the window recovers |

Who decides when the team disagrees: **Tech Lead / Incident Commander**

## 5. Log

| Date | Budget spent | Decision |
|---|---|---|
| 2026-12-24 | Staging baseline only: 74.86% availability (includes deliberate Step 7 `errors` fault drill); 100% requests ≤ 512 ms | Publish Production SLOs (99.0% / 95.0% / 99.0%) and retain 31 days in Prometheus |
