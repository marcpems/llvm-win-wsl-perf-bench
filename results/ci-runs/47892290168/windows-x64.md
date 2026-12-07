# CI perf-bench result: windows-x64

Timestamp (UTC): 2026-12-07_19-23-28 | LLVM commit/ref: main

## Machine spec

| Field | Value |
|---|---|
| Os | Windows |
| OsVersion | Microsoft Windows Server 2025 Datacenter (10.0.26100) |
| Architecture | X64 |
| CpuModel | AMD EPYC 9V74 80-Core Processor |
| PhysicalCores | 2 |
| LogicalCores | 4 |
| MemoryGB | 16 |
| FreeDiskGB | 147 |
| RunnerName | GitHub Actions 1000002402 |
| RunnerLabel | windows-x64 |
| GithubRunId | 47892290168 |

## Results

| Test | Result |
|---|---:|
| Process spawn x200 | 1.63 s |
| Create+delete 2000 1-byte files | 1.75 s |
| Build (llvm-reduce + deps, -j 4) | 2257.62 s |
| lit LLVM::tools/llvm-reduce wall time | 55.53 s |
| lit LLVM::tools/llvm-reduce pass/fail/total | 167/11/207 |
