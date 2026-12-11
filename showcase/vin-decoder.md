---
name: VIN Decoder
website: https://aikitllc.github.io/nhtsa-edge-api/
source_url: https://github.com/AIKitLLC/nhtsa-edge-api
description: Offline VIN decoding in the browser over a compressed snapshot of the NHTSA vPIC dataset
keywords: rust vin decoder nhtsa vpic database offline data
---

Offline VIN decoding in the browser over a compressed snapshot of the NHTSA vPIC dataset

This demo decodes Vehicle Identification Numbers (VINs) entirely in the browser, with no API calls. The full NHTSA vPIC dataset is packed by rulite, a Rust columnar data engine, into a 31.6 MB compressed snapshot (from 143.3 MB of production JSON assets); the live demo ships an 8-table subset of about 4.5 MB covering WMI, makes/models, and VIN decode lookups. The snapshot is a lossless encoding of the dataset: regenerating the production JSON assets from it reproduces 5,345 of 5,345 files byte-identically, and ingest parity is 0 diff over 2,421,618 rows. A native CLI, an MCP catalog channel for agents, and a GitHub release of the full snapshot are distributed from the same repository.

## Additional Resources

- [Live demo](https://aikitllc.github.io/nhtsa-edge-api/)
- [Distribution channels and measured benchmarks](https://github.com/AIKitLLC/nhtsa-edge-api/blob/main/docs/DISTRIBUTION.md)
