## 👋 Backend Systems & AI Infrastructure Engineer

I build distributed systems and AI infrastructure in Go and C++, with a focus on inference gateways, vector databases, and developer tooling. My projects emphasize stdlib-only implementations, low-level systems design, and production-hardened patterns.

---

### 📦 Featured Projects

**🚀 [OmniServe-Go](https://github.com/Mallikarjun-Karalatti/OmniServe-Go)** — Pure-stdlib Go inference gateway exposing an OpenAI-compatible `/v1/chat/completions` API. Implements continuous dynamic batching, prefix-aware consistent-hash routing, circuit breaking with half-open recovery, backpressure, SSE streaming, and cross-process HTTP membership synchronization. Ships with Prometheus/Grafana observability and a Docker Compose multi-gateway stack.

**🧠 [VektorDB](https://github.com/Mallikarjun-Karalatti/VectorDB)** — Sharded vector database with a C++17 execution kernel. Bridges hnswlib (HNSW graph ANN) via a clean `extern "C"` ABI into a Go shard coordinator using FNV-1a consistent hashing, concurrent goroutine fan-out, and Max-Heap Top-K merging. Includes an append-only binary WAL with CRC32 checksums for crash recovery and SIMD-accelerated distance kernels (AVX2/NEON).

**🧑‍💻 [CodePilot](https://github.com/Mallikarjun-Karalatti/codepilot)** — Zero-dependency (Go stdlib only) code intelligence engine. Features an incremental Go AST indexer, hybrid retrieval pipeline combining dense cosine vector search with lexical scoring, a ReAct agent loop, and a Model Context Protocol (MCP) stdio server. Includes a React/TypeScript observability console for workspace and agent trace inspection.

**⚡ [Redis_as_Cache_Aside](https://github.com/Mallikarjun-Karalatti/Redis_as_Cache_Aside)** — Production-hardened Redis Cache-Aside implementation in Go. Implements single-flight stampede protection via Lua-validated distributed locks, negative caching with short-TTL sentinel hashes, atomic write invalidation, and multi-tenant key namespacing with bounded staleness.

---

### 🧰 Skills

**Languages:** Go · C++17 · TypeScript · Lua · SQL  
**Systems:** Consistent hashing · Circuit breaking · Write-Ahead Logs · Sharding · Backpressure · SSE/WebSocket streaming  
**AI Infrastructure:** Inference gateways · Vector databases (HNSW) · Code intelligence · MCP servers · Embedding pipelines  
**Caching & Data:** Redis · Cache-aside patterns · Stampede protection · Key namespacing  
**Observability:** Prometheus · Grafana · Structured telemetry  
**Frontend (supporting):** React · Vite · Tailwind CSS

---

📫 [LinkedIn](https://www.linkedin.com/in/mallikarjun-karalatti-9b4a161b7/)
