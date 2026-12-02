<div align="center">
  <img src="./banner.svg" alt="Prasanna Marihalkar — Systems, C++, Linux, Networking, Backend Engineering" width="100%" />
</div>

<br/>

I am a Computer Science undergraduate at **PES University (RR Campus)** focused on **Systems Engineering, C++, Linux, Networking, Low-Latency Systems, and Trading Infrastructure**, alongside **Backend Engineering and General Software Development**.

My work centers on understanding what happens underneath an application — from `/proc` kernel telemetry, `softnet_stat` / PSI contention, and TCP/UDP socket behavior to lock-free concurrency, deterministic matching engines, and transactional backend APIs.

---

## Flagship Engineering Projects

| Project | Domain | Stack | Key Engineering & Verified Evidence |
| :--- | :--- | :--- | :--- |
| [**AURA-Linux-Host-Networking**](https://github.com/PrasannaMarihalkar/AURA-Linux-Host-Networking) | Linux Kernel Telemetry & Tail-Latency Control | Python, Linux `/proc`, cgroups v2, PSI, JSON Schema | Adaptive root-cause-aware controller diagnosing CPU vs. softirq/network contention; schema-validated measurement contract; **189 passed, 1 skipped** in WSL2 Linux `pytest` suite (`188 passed, 2 skipped` on Windows) |
| [**Meridian-Trading-Surveillance**](https://github.com/PrasannaMarihalkar/Meridian-Trading-Surveillance) | Trading Infrastructure & Market Surveillance | C++17, TypeScript, Node.js, PostgreSQL/PGlite, WebSockets | Price-time matching engine (`2.73M orders/sec`, p99 `1.06 µs` in WSL2 C++ benchmark) bridged to an ACID transactional risk, RBAC, and cosine-similarity surveillance backend; **6 TS/DB integration & concurrency suites passing** |
| [**cpp-lockfree-queue**](https://github.com/PrasannaMarihalkar/cpp-lockfree-queue) | Low-Latency Concurrency | C++17, Atomics (`acquire`/`release`), CMake | Cache-line-isolated SPSC ring buffer; verified under Release, ASan+UBSan, and TSan (`10M`-item stress test); **375.9M items/sec** throughput & **425 ns** p99 round-trip vs `8,153 ns` mutex baseline |
| [**multicast-orderbook**](https://github.com/PrasannaMarihalkar/multicast-orderbook) | Market Data & Wire Protocols | C++17, UDP Multicast, Packed Wire Protocol | Multicast exchange simulator and feed handler reconstructing a price-level L2 book with gap detection & snapshot recovery; `-Wall -Wextra -Wpedantic -Werror` + ASan/UBSan/TSan clean |
| [**udp-gap-detector**](https://github.com/PrasannaMarihalkar/udp-gap-detector) | Packet Loss & Kernel Buffering | C++17, UDP Sockets (`SO_RCVBUF`) | Sequence gap detector distinguishing network-layer drops from silent kernel `SO_RCVBUF` drops; late-arrival gap fill tracking + sanitized unit tests |
| [**tcp-latency-lab**](https://github.com/PrasannaMarihalkar/tcp-latency-lab) | Socket & Kernel Latency Analysis | C++17, `TCP_NODELAY`, `TCP_QUICKACK`, CPU Affinity | Echo latency harness comparing Nagle, `TCP_NODELAY`, `TCP_QUICKACK` (re-armed per `recv`), and CPU core pinning with percentile histograms |

---

## Backend & Full-Stack Engineering

- [**socratic-mirror**](https://github.com/PrasannaMarihalkar/socratic-mirror) — FastAPI + React/Vite Socratic learning assistant with lazy-initialized Supabase/Groq clients, bounded request validation, per-session rate limiting, and passing backend/frontend CI builds.
- [**Project-Management-System**](https://github.com/PrasannaMarihalkar/Project-Management-System) — Django Kanban & project tracker with fail-closed `SECRET_KEY`/`DEBUG` configuration, `POST`-only logout, CSV formula-injection escaping, XSS-safe DOM rendering, and **19 passing Django tests**.

---

## Core Technical Stack

- **Systems & Low-Latency:** C++17, Lock-Free SPSC Ring Buffers (`acquire`/`release`, cache-line alignment), POSIX Sockets (`TCP_NODELAY`, `TCP_QUICKACK`, `SO_RCVBUF`, UDP Multicast), Linux `/proc` (`stat`, `softnet_stat`, `pressure/cpu`), `cgroups v2`, `pthread_setaffinity_np`, ASan/UBSan/TSan
- **Backend & Data:** Python (FastAPI, Django, Pytest), TypeScript / Node.js, PostgreSQL, WebSockets, REST APIs, Docker, GitHub Actions CI
- **ML & Foundations:** PyTorch / NumPy neural networks from scratch, scikit-learn, pandas, Data Structures & Algorithms

---

## Competitive Programming & Problem Solving

| Platform | Handle | Verified Standing |
| :--- | :--- | :--- |
| **Codeforces** | [`PrasannaCM5`](https://codeforces.com/profile/PrasannaCM5) | Rating **1228** (Pupil, max **1293**) · **61** contests · **461** unique problems solved |
| **LeetCode** | [`Prasanna_C_Marihalkar`](https://leetcode.com/u/Prasanna_C_Marihalkar) | **153** problems solved · Contest rating **1596.33** (top **25.13%**, **5** contests) |

---

## Experience & Activities

> *(Note: Existing profile entries retained pending owner verification of exact role titles/dates for DecodeLabs, BSERC, PI Labs, and SIH 2024.)*

- **Open-Source & Research Engineering** — Author of [AURA](https://github.com/PrasannaMarihalkar/AURA-Linux-Host-Networking) (Linux host-networking tail-latency diagnosis and control) and [Meridian](https://github.com/PrasannaMarihalkar/Meridian-Trading-Surveillance) (C++ matching engine + market surveillance).
- **PES University (RR Campus)** — B.Tech in Computer Science & Engineering; Systems, Networking, and Software Engineering coursework.

---

## Contribution Activity

<div align="center">
  <img src="https://raw.githubusercontent.com/PrasannaMarihalkar/PrasannaMarihalkar/output/github-contribution-grid-snake.svg" alt="GitHub contribution snake" width="100%" />
</div>

---

## Contact

- **GitHub:** [github.com/PrasannaMarihalkar](https://github.com/PrasannaMarihalkar)
- **LinkedIn:** [linkedin.com/in/prasanna-marihalkar-a4162a332](https://linkedin.com/in/prasanna-marihalkar-a4162a332)
- **Email:** [prasannacm.in@gmail.com](mailto:prasannacm.in@gmail.com)
