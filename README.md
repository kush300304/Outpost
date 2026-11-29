# Outpost 🛰️
**A fault-tolerant edge/origin request router in C++17**

[![CI](https://github.com/kush300304/Outpost/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/kush300304/Outpost/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C.svg)

Outpost routes requests through three caching edge servers in front of a single source of truth. When that
origin fails, the edges keep answering from cache and accept writes into a durable queue. When it recovers,
the queued writes are replayed in order, and each one takes effect exactly once: none is lost, and none is
applied twice.

![The Outpost dashboard: the live request flow and the guided demo](docs/images/dashboardLight.png)

---

### 🚀 Key Features
- **Survives origin failure:** a circuit breaker per edge fails fast, serves cached copies as `STALE`, and tests
  recovery with a single probe instead of a flood of retries.
- **No lost or double-applied writes:** writes accepted during an outage go to a durable write-ahead log at the
  edge and are replayed in order. Versioned last-writer-wins makes every replay safe.
- **Consistent-hash routing:** 150 virtual nodes per edge, so adding or losing an edge moves only its share of
  the keys.
- **Standard HTTP caching:** `ETag`, `304 Not Modified`, revalidation with the origin, `stale-if-error`, and
  purge across every edge.
- **Fast durable writes:** group commit lets concurrent writes share one disk flush.
- **Hand-built core:** the hash ring, LRU cache, token bucket, circuit breaker and write-ahead log in `common/`
  use no third-party code.
- **Live dashboard:** watch requests flow, break the origin on purpose, and see the system recover.

---

### 🏗️ Architecture

```mermaid
flowchart LR
    client([Client]) -->|":8080"| router["router<br/>consistent hashing"]
    router --> e1["edge-1"]
    router --> e2["edge-2"]
    router --> e3["edge-3"]
    e1 & e2 & e3 --> writeapi["write-api<br/>validation"]
    writeapi --> storage[("storage<br/>versioned KV + WAL")]
    browser([Browser]) -->|":8090"| dashboard["dashboard"] --> router
```

- **`services/router`:** the stateless entry point. It hashes each key to its edge, health-checks the edges,
  fails over, and fans purges out.
- **`services/edge` ×3:** an LRU cache with HTTP caching, per-client rate limiting, a circuit breaker, and a
  durable write queue.
- **`services/write-api`:** validates every request; the only client of storage.
- **`services/storage`:** the source of truth, a versioned key-value store made durable by a write-ahead log.
- **`services/dashboard`:** a live view of the cluster with a guided demo (nginx + plain JavaScript).
- **`common/`:** the shared, hand-built primitives the services are made of.

---

### 📊 Results

| Measured | Result |
|---|---|
| Acknowledged writes lost in chaos tests (storage, write-api and an edge killed under load) | **0** (2834 / 2834 kept) |
| Durable write latency (p50, 2587 requests/s), before → after group commit | **113.9 ms → 7.9 ms** |
| Cache-hit latency through the router (p50 / p99, 2587 requests/s) | **0.98 / 2.45 ms** |
| Conditional reads answered `304` with no body (1 % writes, 4 KiB values) | **77.4 %** |
| Time for every edge to detect an origin outage | **0.7–5.3 s** |

Measured on one laptop (Ryzen 5 5600H, WSL2, Docker Desktop). The raw output of every run is in
[`benchmarks/results/`](benchmarks/results/README.md), and the method is in [docs/benchmarks.md](docs/benchmarks.md).

---

### 🛠️ Tech Stack
- **Language and build:** C++17, CMake
- **Libraries:** cpp-httplib, nlohmann/json, spdlog, GoogleTest (the `common/` library itself uses none of
  them)
- **Runtime:** Docker Compose, nginx
- **Quality:** GitHub Actions, AddressSanitizer, UndefinedBehaviorSanitizer, ThreadSanitizer, clang-format, k6

---

### 🚦 Getting Started
1. **Prerequisites:** Docker with Compose v2 (Docker Desktop on Windows or macOS).
2. **Start the stack:**
   ```bash
   git clone https://github.com/kush300304/Outpost.git && cd Outpost
   docker compose up -d --build --wait
   ```
3. **Open the dashboard:** http://localhost:8090, then click **Run all steps**.
4. **Talk to the API:**
   ```bash
   curl -X PUT localhost:8080/key/hello -d world
   curl -i localhost:8080/key/hello                         # X-Cache: HIT, ETag: "<version>-edge-N"
   curl -i -H 'Cache-Control: no-cache' localhost:8080/key/hello   # X-Cache: REVALIDATED
   curl -X POST localhost:8080/purge/key/hello              # removed from every edge
   ```

- **Logs:** `docker compose logs -f edge-1 edge-2 edge-3`.
- **Stop:** `docker compose down`.
- **Without Docker:** build with CMake, then run `scripts/localCluster.sh start`.

---

### 🧪 Testing
- `ctest --test-dir build`: 164 unit and in-process tests, also run under ASan, UBSan and TSan.
- `scripts/integrationTest.sh`: 22 end-to-end checks against the running cluster.
- `scripts/chaosTest.sh`: kills storage, write-api and an edge under load, and passes only if no acknowledged
  write was lost.
- `scripts/dashboardAcceptance.sh`: the outage and recovery sequence, through the dashboard.
- `scripts/runBenchmark.sh`: a k6 load test that saves its results under `benchmarks/results/`.

CI runs the build, the tests, both sanitizer builds, the style checks and the integration test on every push.

---

### 📂 Documentation
- [Architecture](docs/architecture.md): components, request paths, durability and consistency
- [Design decisions](docs/adr/README.md): eight short decision records with their trade-offs
- [Benchmarks](docs/benchmarks.md): how the numbers were measured, and every result
- [Edge stats API](docs/statsApi.md): what each edge reports at `/debug/stats`

---

[MIT License](LICENSE) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)
