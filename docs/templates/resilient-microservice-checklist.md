
# Resilient Microservice Checklist

**Service:** `<!-- e.g., returns-service, refund-service, carrier-gateway -->`
**Owner:** `@handle`
**RFC / ADR:** `docs/rfcs/...`
**Runbook:** `docs/runbooks/...`

> **How to use this (DO-CONFIRM):** Do the work using your normal engineering judgment, then stop at each pause point and confirm every box takes under 90 seconds to verify. If an item doesn't apply, strike it through with a brief reason rather than silently skipping it.

---

## Pause Point 1: Design & RFC (Before Coding)

- [ ] **Failure modes & blast radius mapped** — Defined what happens when each downstream dependency is slow or completely down (fail open vs. fail closed).
- [ ] **Idempotency guaranteed on all mutating endpoints** — Safe to retry writes, webhooks, and queue consumers without duplicate side effects.
- [ ] **Latency budget & backpressure strategy defined** — Agreed on max queue depth, rate limits, or load-shedding rules before cascading failures occur.
- [ ] **Data schema & contract evolution is backward-compatible** — Supports expand-and-contract deploys (including `common-events` schemas) so old and new versions can run side-by-side.
- [ ] **Global exception handler & error contract defined** — All unhandled exceptions route to a centralized handler that logs structured context, strips sensitive internals, and returns consistent error codes.
- [ ] **[Comm Check] Upstream & downstream owners aligned on SLAs** — Explicitly confirmed expected peak QPS, retry policies, and breaking-change notice with dependent service owners.

---

## Pause Point 2: Production Readiness (Before Traffic)

- [ ] **Explicit timeouts set on every outbound I/O call** — No default/infinite timeouts on HTTP, gRPC, DB queries, or cache clients.
- [ ] **Retries use exponential backoff + jitter (with a cap)** — Prevents thundering herds and retry storms during partial outages.
- [ ] **Liveness and readiness probes are separated** — Liveness checks only process health (never downstream DBs) so a dependency outage doesn't trigger restart loops.
- [ ] **Golden signals dashboard & actionable alerts are live** — Latency, traffic, errors, and saturation are visible; alerts page on symptoms, not noise.
- [ ] **Kill-switch, feature flag, or rollback path tested** — Verified you can safely shed traffic or revert in under 5 minutes without data corruption.
- [ ] **[Comm Check] On-call runbook reviewed by a non-author** — Another engineer confirmed they can diagnose and mitigate a page at 3 AM using only the dashboard and the runbook in `docs/runbooks/`.