# Changelog

All notable changes to `octomap-mcp` are documented in this file.

## [Unreleased]

### Added
- **`octomap-mcp`**: Model Context Protocol server (stdio) for 3D spatial debugging of ROS 2 `.mcap` recordings from LLM clients. Tools: `inspect_mcap`, `build_voxel_window`, `raycast_clearance` (single ray or swept corridor, occupied vs unknown), `query_region_occupancy`, `check_obstacle_persistence` (per-voxel hit-frame counts: ghost vs solid obstacle), `render_anomaly_rrd` (Rerun `.rrd` export, `--features rerun`) and `list_windows`. LRU window cache, path allow-listing, bounded outputs, synthetic demo flight (`--write-demo-bag`).
- **`octomap-mcap`**: pure-Rust ROS 2 MCAP reader (zstd/lz4/uncompressed chunks, chunk-index seeking), CDR, `PointCloud2` and `TFMessage` decoding, chained TF lookups with interpolation, and a small MCAP writer.
