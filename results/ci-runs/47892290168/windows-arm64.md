# CI perf-bench result: windows-arm64

Timestamp (UTC): 2026-12-07_11-13-07 | LLVM commit/ref: main

## Machine spec

| Field | Value |
|---|---|
| Os | Windows |
| OsVersion | Microsoft Windows 11 Enterprise (10.0.26200) |
| Architecture | Arm64 |
| CpuModel | Cobalt 100 |
| PhysicalCores | 4 |
| LogicalCores | 4 |
| MemoryGB | 16 |
| FreeDiskGB | 219.9 |
| RunnerName | GitHub Actions 1000002404 |
| RunnerLabel | windows-arm64 |
| GithubRunId | 47892290168 |

## Results

| Test | Result |
|---|---:|
| Process spawn x200 | 2.6 s |
| Create+delete 2000 1-byte files | 2.37 s |
| Build (llvm-reduce + deps, -j 4) | 1646.42 s |
| lit LLVM::tools/llvm-reduce wall time | 116.28 s |
| lit LLVM::tools/llvm-reduce pass/fail/total | 168/8/207 |
