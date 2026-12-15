# CI perf-bench result: linux-x64

Timestamp (UTC): 2026-12-15_01-10-02 | LLVM commit/ref: main

## Machine spec

| Field | Value |
|---|---|
| Os | Linux |
| OsVersion | Ubuntu 26.04.1 LTS |
| Architecture | X64 |
| CpuModel | AMD EPYC 9V45 96-Core Processor |
| PhysicalCores | 2 |
| LogicalCores | 4 |
| MemoryGB | 15.6 |
| FreeDiskGB | 86.8 |
| RunnerName | GitHub Actions 1000002406 |
| RunnerLabel | linux-x64 |
| GithubRunId | 49431285006 |

## Results

| Test | Result |
|---|---:|
| Process spawn x200 | 0.15 s |
| Create+delete 2000 1-byte files | 0.66 s |
| Build (llvm-reduce + deps, -j 4) | 1515.47 s |
| lit LLVM::tools/llvm-reduce wall time | 6.47 s |
| lit LLVM::tools/llvm-reduce pass/fail/total | 168/11/207 |
