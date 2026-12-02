<div align="center">
  <img src="./assets/banner.svg" alt="Prasanna Marihalkar — Building reliable, performance-sensitive systems in C++, Linux, Networking, and Backend Engineering" width="100%" />
</div>

<br/>

**Prasanna Marihalkar** · **Systems &amp; Backend Engineering**  
`C++` · `Linux` · `Networking` · `Low-Latency Systems` · `Trading Infrastructure`

Building reliable, performance-sensitive systems — from Linux kernel telemetry and socket-level latency measurement to lock-free concurrency and transactional backends.

[LinkedIn](https://linkedin.com/in/prasanna-marihalkar-a4162a332) · [GitHub](https://github.com/PrasannaMarihalkar) · [LeetCode](https://leetcode.com/u/Prasanna_C_Marihalkar) · [Codeforces](https://codeforces.com/profile/PrasannaCM5) · [Email](mailto:prasannacm.in@gmail.com)

---

## About

I am a Computer Science undergraduate at **PES University (RR Campus)**. I enjoy working close to the system boundary — understanding how operating systems, kernel networking, concurrency, and memory layout govern real application tail latency and reliability.

Across my projects, I focus on building measurable systems, testing them under sanitizers (`ASan`, `UBSan`, `TSan`) and multi-version CI, and verifying every performance or correctness claim with reproducible harnesses rather than guesswork.

---

## Selected Engineering Work

### 1. [AURA — Linux Host Networking](https://github.com/PrasannaMarihalkar/AURA-Linux-Host-Networking) *(Academic Team Research Project)*

<img src="./assets/arch-aura.svg" alt="AURA Linux Host Networking architecture diagram showing /proc telemetry, schema contract, root-cause engine, and cgroup v2 actuation" width="100%" />

- **Problem:** Networked services suffer tail-latency spikes from distinct root causes — CPU scheduling contention vs. kernel `softirq`/NAPI packet processing — where naive mitigation can worsen latency.
- **Engineering (Personal Ownership):** Integrated the unified runtime daemon, HTTP ingestion server, monotonic freshness + `boot_id` validation, and telemetry/control hardening (`feat/prasanna-master-integration` PR `#10` and `portfolio/aura-fixes` PR `#12`, preserving teammate PRs `#9` and `#11`).
- **Architecture:** Collects `/proc/stat`, `/proc/pressure/cpu`, and `/proc/net/softnet_stat` telemetry under a JSON Schema Draft 2020-12 contract, classifies contention vs. softirq pressure, and applies reversible `cgroup v2` `cpu.weight` adjustments only when freshness and allowlist guards pass.
- **Challenge Resolved:** Fixed Linux 5.x/6.x `/proc/net/softnet_stat` column-12 `cpu_id` parsing (which broke on multi-core hosts when reading column 11), enforced bounded-queue HTTP `503` backpressure *before* JSONL persistence to prevent duplicate records on retry, and surfaced `"failed"` rollback status accurately.
- **Evidence:** **189 passed, 1 skipped** in WSL2 Linux `pytest` (`188 passed, 2 skipped` on Windows); **4/4** Python (`3.10`–`3.13`) GitHub Actions matrix jobs passing on PR `#12`.
- **Limitations:** Observe-only by default; active `cgroup v2` actuation requires a Linux host with cgroup v2 delegation and is still experimental outside controlled lab runs.
- **Explore:** [Repository](https://github.com/PrasannaMarihalkar/AURA-Linux-Host-Networking) · [Integration PR #12](https://github.com/PrasannaMarihalkar/AURA-Linux-Host-Networking/pull/12) · [Methodology](https://github.com/PrasannaMarihalkar/AURA-Linux-Host-Networking/blob/main/docs/EXPERIMENT_METHODOLOGY.md)

---

### 2. [MERIDIAN — Trading Infrastructure &amp; Market Surveillance](https://github.com/PrasannaMarihalkar/Meridian-Trading-Surveillance)

<img src="./assets/arch-meridian.svg" alt="Meridian architecture diagram separating the standalone C++20 matching engine from the PostgreSQL-authoritative execution and surveillance pipeline" width="100%" />

- **Problem:** Financial trading platforms require deterministic price-time matching, atomic ledger accounting, strict pre-trade risk controls, and post-trade anomaly detection — without sacrificing auditability.
- **Engineering:** Built both a standalone C++20 price-time matching engine (with IPC bridge) and a full-stack TypeScript/Node.js + PostgreSQL execution, RBAC, and cosine-similarity surveillance system *(simulated venue for engineering study, not a live exchange)*.
- **Architecture:** Intentionally separates the **standalone C++20 matching engine** (`std::map` + `std::list` order book, `LIMIT`/`IOC`/`CANCEL`) from the **PostgreSQL-authoritative application path**, where row-level locks, database triggers, and `v_trade_blotter` enforce double-entry cash and position invariants.
- **Challenge Resolved:** Fixed `int64_t` quantity overflow in the C++ CLI parser, fixed `IOC` frontend order payloads and `v_trade_blotter` `instrument_id` filtering, added RBAC enforcement on diagnostic routes, and rewrote the C++ benchmark harness with `std::chrono::steady_clock` and `std::mt19937_64` to eliminate deterministic bias.
- **Evidence:** C++20 matching engine measured at **2,810,985 orders/sec** (`p50: 201 ns`, `p99: 1,110 ns` over 100k mixed `LIMIT`/`IOC`/`CANCEL` ops in WSL2); **10/10** GitHub Actions CI jobs green on `main` (Native PostgreSQL 16, PGlite, C++ ASan/UBSan, IPC bridge, TruffleHog secret scan).
- **Limitations:** Single-node simulated venue; cross-process PostgreSQL isolation tests require native PostgreSQL (skipped under single-process PGlite).
- **Explore:** [Repository](https://github.com/PrasannaMarihalkar/Meridian-Trading-Surveillance) · [Performance Report](https://github.com/PrasannaMarihalkar/Meridian-Trading-Surveillance/blob/main/docs/PERFORMANCE_REPORT.md) · [Main CI Run](https://github.com/PrasannaMarihalkar/Meridian-Trading-Surveillance/actions/runs/46876922694)

---

### 3. [C++17 Lock-Free SPSC Queue](https://github.com/PrasannaMarihalkar/cpp-lockfree-queue)

<img src="./assets/arch-spsc.svg" alt="C++17 Lock-Free SPSC Ring Buffer diagram showing 64-byte cache-line isolation and acquire/release ordering" width="100%" />

- **Problem:** Mutex-protected queues suffer severe tail-latency spikes (`p99`/`p99.9`) under thread contention due to kernel lock contention and cache-line bouncing.
- **Engineering:** Designed and benchmarked a header-only, zero-dependency C++17 single-producer single-consumer (SPSC) ring buffer against a `std::mutex` + `std::queue` baseline.
- **Architecture:** Isolates `head_`, `tail_`, and shadow cache indices on separate 64-byte cache lines (`alignas(64)`), uses `memory_order_release`/`acquire` without CAS loops or `seq_cst` overhead, and enforces power-of-two capacity at compile time (`& kMask`).
- **Challenge Resolved:** Fixed `~SPSCQueue()` object lifetime bugs for non-default-constructible/move-only types using `std::aligned_storage_t` and explicit `~T()` draining, and replaced `assert()` with an `NDEBUG`-safe `CHECK()` macro so Release builds still execute all assertions.
- **Evidence:** **375.9M–468.9M items/sec** throughput vs. **7.8M–8.3M items/sec** mutex baseline in WSL2 (`g++ -O3 -DNDEBUG`); ping-pong round-trip **p99 `424–425 ns`** vs. **`8,153–10,669 ns`** mutex; **5/5** tests pass under Release, ASan+UBSan, and TSan.
- **Limitations:** Strictly single-producer, single-consumer; unpinned WSL2 runs include occasional OS scheduler outliers in `max` latency.
- **Explore:** [Repository](https://github.com/PrasannaMarihalkar/cpp-lockfree-queue) · [Raw Benchmark Output](https://github.com/PrasannaMarihalkar/cpp-lockfree-queue/blob/main/benchmark_output.txt)

---

## Systems &amp; Networking Laboratory

<img src="./assets/arch-networking-lab.svg" alt="Systems and Networking Laboratory overview covering udp-gap-detector, tcp-latency-lab, and multicast-orderbook" width="100%" />

- **[`udp-gap-detector`](https://github.com/PrasannaMarihalkar/udp-gap-detector)** — Sequence-number gap detector distinguishing network-layer packet loss from silent kernel `SO_RCVBUF` drops; fixed `bind()` startup synchronization, wire vs. sequence-space loss accounting, late-fill `total_dropped_` decrementing, and `FLAG_LAST` straggler draining (`-Werror` + ASan/UBSan CI green).
- **[`tcp-latency-lab`](https://github.com/PrasannaMarihalkar/tcp-latency-lab)** — C++17 TCP echo latency harness measuring baseline Nagle, `TCP_NODELAY`, `TCP_QUICKACK` (re-armed per `recv`), and `pthread_setaffinity_np` CPU pinning (`P50: 64.8–79.8 µs`, `P99: 230.9–329.8 µs` on WSL2 loopback) with `EINTR` retries and empty-stats guards (`-Werror` + ASan/UBSan CI green).
- **[`multicast-orderbook`](https://github.com/PrasannaMarihalkar/multicast-orderbook)** — UDP multicast (`239.1.1.1:9901`) exchange simulator and L2 feed handler with gap detection and snapshot recovery; eliminated duplicate `seq_++` increments, padded `MsgHeader` to 24 bytes with `std::memcpy` decoding, and fixed packed-struct UBSan alignment errors (ASan/UBSan/TSan clean, `0` gaps in `./demo`).

---

## Backend, Full-Stack &amp; Applied Engineering

- **[`socratic-mirror`](https://github.com/PrasannaMarihalkar/socratic-mirror)** — FastAPI + React/Vite learning assistant using an 8-level Socratic prompting pipeline; hardened with lazy Settings/client initialization, bounded Pydantic schemas, per-session `429` rate limiting, and passing backend/frontend CI.
- **[`Project-Management-System`](https://github.com/PrasannaMarihalkar/Project-Management-System)** *(Team Academic Project)* — Django Kanban tracker; security hardening PR (`#1`) adds fail-closed `DEBUG`/`SECRET_KEY`, `POST`-only logout, CSV formula-injection escaping, XSS-safe DOM rendering, and **19 passing Django tests**.
- **[`sdet-saucedemo-automation`](https://github.com/PrasannaMarihalkar/sdet-saucedemo-automation)** — Python + Selenium + `pytest` Page Object Model suite with explicit `WebDriverWait` synchronization and green GitHub Actions Chrome CI.

<details>
<summary>AI / ML &amp; Data Foundations (supporting coursework &amp; exploration)</summary>

- [`neural-network-scratch`](https://github.com/PrasannaMarihalkar/neural-network-scratch) — NumPy neural network from scratch + PyTorch CNN on MNIST (with held-out validation split).
- [`credit-card-fraud-detection`](https://github.com/PrasannaMarihalkar/credit-card-fraud-detection) — Imbalanced fraud classification pipeline (Logistic Regression, Random Forest, XGBoost, SMOTE, SHAP) with post-split `StandardScaler`.
- [`stayease-hotel-booking-analysis`](https://github.com/PrasannaMarihalkar/stayease-hotel-booking-analysis) — Statistical EDA of 102k+ hotel bookings (`Antonio et al., 2019, CC BY 4.0`).

</details>

---

## Technical Skills

| Area | Demonstrated Through Projects &amp; CI |
| :--- | :--- |
| **Systems &amp; Languages** | `C++17` / `C++20`, `C`, `Python` |
| **OS &amp; Networking** | Linux (`/proc`, `cgroups v2`, PSI), POSIX Sockets, `TCP_NODELAY`, `TCP_QUICKACK`, `SO_RCVBUF`, UDP Multicast, Lock-Free Concurrency |
| **Backend &amp; Databases** | `Node.js`, `TypeScript`, `FastAPI`, `Django`, `PostgreSQL`, `REST APIs`, `WebSockets` |
| **Tools &amp; Verification** | `Git`, `GitHub Actions`, `CMake`, `Docker`, `pytest`, `ASan`, `UBSan`, `TSan` |

---

## Education &amp; Competitive Programming

- **PES University (RR Campus)** — B.Tech in Computer Science &amp; Engineering
- **Codeforces ([`PrasannaCM5`](https://codeforces.com/profile/PrasannaCM5)):** Current Rating **1228** (Pupil) · Peak Rating **1293** · **461** unique problems solved (`61` contests)
- **LeetCode ([`Prasanna_C_Marihalkar`](https://leetcode.com/u/Prasanna_C_Marihalkar)):** **153** problems solved (`C++`) · Contest Rating **1596** (`5` contests, Top **25.13%**)

---

## Contribution Activity

<div align="center">
  <img src="https://raw.githubusercontent.com/PrasannaMarihalkar/PrasannaMarihalkar/output/github-contribution-grid-snake.svg" alt="GitHub contribution activity snake" width="100%" />
</div>

---

## Contact

I am open to **Software Development Engineering, Backend Engineering, Systems/Infrastructure, C++/Networking, and Trading Infrastructure** internships.

- **LinkedIn:** [linkedin.com/in/prasanna-marihalkar-a4162a332](https://linkedin.com/in/prasanna-marihalkar-a4162a332)
- **Email:** [prasannacm.in@gmail.com](mailto:prasannacm.in@gmail.com)
- **GitHub:** [github.com/PrasannaMarihalkar](https://github.com/PrasannaMarihalkar)
