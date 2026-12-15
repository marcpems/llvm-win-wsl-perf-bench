# CI perf-bench result: windows-arm64

Timestamp (UTC): 2026-12-14_17-07-44 | LLVM commit/ref: main

## Machine spec

| Field | Value |
|---|---|
| Os | Windows |
| OsVersion | Microsoft Windows 11 Enterprise (10.0.26200) |
| Architecture | Arm64 |
| CpuModel | Cobalt 200 |
| PhysicalCores | 4 |
| LogicalCores | 4 |
| MemoryGB | 16 |
| FreeDiskGB | 219.9 |
| RunnerName | GitHub Actions 1000002407 |
| RunnerLabel | windows-arm64 |
| GithubRunId | 49431285006 |

## Results

| Test | Result |
|---|---:|
| Process spawn x200 | 1.82 s |
| Create+delete 2000 1-byte files | 1.47 s |
| Build (llvm-reduce + deps, -j 4) | 1108.67 s |
| lit LLVM::tools/llvm-reduce wall time | 83.01 s |
| lit LLVM::tools/llvm-reduce pass/fail/total | 168/8/207 |
