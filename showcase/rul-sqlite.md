---
name: rul-sqlite
website: https://aikitllc.github.io/rul-sqlite/
source_url: https://github.com/AIKitLLC/rul-sqlite
description: A frame-first columnar SQL engine in Rust, running as WebAssembly in the browser
keywords: rust sqlite sql database columnar browser
---

A frame-first columnar SQL engine in Rust, running as WebAssembly in the browser

rul-sqlite (rulite) is a frame-first columnar engine written in Rust: dictionary-encoded text columns, hash joins, a SQL subset, and persistence, compiled to WebAssembly so the same engine runs natively and in the browser. The live site runs the engine in the page and publishes measured head-to-head benchmarks against SQLite — for example text-equality lookups around 5.9× faster and text GROUP BY around 70× faster on the published workloads (see the benchmark tables on the site for data, method, and scope). It stores derived, rebuildable snapshots; the NHTSA vPIC VIN decoder is one of its production data packs.

## Additional Resources

- [Live site and benchmarks](https://aikitllc.github.io/rul-sqlite/)
- [VIN Decoder demo built on rulite](https://aikitllc.github.io/nhtsa-edge-api/)
