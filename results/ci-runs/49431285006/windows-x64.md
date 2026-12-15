# CI perf-bench result: windows-x64

Timestamp (UTC): 2026-12-15_01-15-08 | LLVM commit/ref: main

## Machine spec

| Field | Value |
|---|---|
| Os | Windows |
| OsVersion | Microsoft Windows Server 2025 Datacenter (10.0.26100) |
| Architecture | X64 |
| CpuModel | AMD EPYC 9V45 96-Core Processor |
| PhysicalCores | 2 |
| LogicalCores | 4 |
| MemoryGB | 16 |
| FreeDiskGB | 219.9 |
| RunnerName | GitHub Actions 1000002408 |
| RunnerLabel | windows-x64 |
| GithubRunId | 49431285006 |

## Results

| Test | Result |
|---|---:|
| Process spawn x200 | 1.14 s |
| Create+delete 2000 1-byte files | 0.92 s |
| Build (llvm-reduce + deps, -j 4) | 1560.68 s |
| lit LLVM::tools/llvm-reduce wall time | 34.31 s |
| lit LLVM::tools/llvm-reduce pass/fail/total | 167/11/207 |
