# CI perf-bench result: linux-x64

Timestamp (UTC): 2026-12-07_19-18-46 | LLVM commit/ref: main

## Machine spec

| Field | Value |
|---|---|
| Os | Linux |
| OsVersion | Ubuntu 26.04.1 LTS |
| Architecture | X64 |
| CpuModel | AMD EPYC 7763 64-Core Processor |
| PhysicalCores | 2 |
| LogicalCores | 4 |
| MemoryGB | 15.6 |
| FreeDiskGB | 86.7 |
| RunnerName | GitHub Actions 1000002403 |
| RunnerLabel | linux-x64 |
| GithubRunId | 47892290168 |

## Results

| Test | Result |
|---|---:|
| Process spawn x200 | 0.21 s |
| Create+delete 2000 1-byte files | 0.91 s |
| Build (llvm-reduce + deps, -j 4) | 2368.27 s |
| lit LLVM::tools/llvm-reduce wall time | 9.24 s |
| lit LLVM::tools/llvm-reduce pass/fail/total | 168/11/207 |
