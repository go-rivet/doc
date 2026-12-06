
# Purpose

A **minimal task runner** with simplified syntax, streamlined operation, and an embedded Lua scripting engine.


## Why Rivet?

### Grow without outgrowing your Taskfile

Taskfiles are great when you start out. Simple commands are clean and easy to read. The problem shows up later, when you try to do something even moderately complicated: nested loops, real conditions, or dynamic variables. YAML and Go templates are clumsy at this. Logic gets messy fast, and at some point you hit a wall and move on to alternatives.

Rivet resolves that complexity by building [Lua](../usage/lua.md) directly into the runner. You keep your tasks and dependencies in a standard Taskfile, and when a workflow becomes more advanced or requires fine-grained control, embedded Lua gives you a clean, idiomatic way to handle it.

### Portable workflows

Rivet is for people who want cross-platform workflows without maintaining separate Bash and PowerShell scripts. Because Lua is built right into the binary, your control flow, file checks, and loops run identically everywhere.

The actual shell commands you run still depend on the OS, of course, but the orchestration around them stays completely portable.

### Human and AI workflows

Keeping workflows as named tasks (`rivet --list` and `rivet --list-all`) gives both humans and AI agents a clear structure to work with. When logic is needed, a Lua script inside a Taskfile is easier to write, review, and maintain than dense templates or fragile shell one-liners.

AI can write a complex Makefile or shell script in seconds, which is great until you actually have to read, debug, or maintain it six months later. Lua is a much better target for LLM code generation: concise, reliable, and easy to read.

Keeping workflows as named tasks (`rivet --list` and `rivet --list-all`) gives both humans and AI agents a clear structure to work with. When logic is needed, a Lua script inside a Taskfile is easier to write, review, and maintain than dense templates or fragile shell one-liners.


## Benchmarks

### Operational Metrics

!!! abstract "Methodology"
    The purpose of these operational metrics is to assess Rivet's suitability for deploying, operating, and developing Taskfiles.
    The comparison is made against Makefiles, shell scripts, and cURL — the foundations of modern software systems (despite being 50, 37 and 30 years old respectively at the time of writing in 2026).

    **Philosophy:** "Less is more"


| Metric | Rivet | Task | Factor |
| :--- | :---: | :---: | :---: |
| **Executable Size** | **11 MB** | 51 MB | **4.64x smaller** |
| **CLI Parameters** | **44** | 46 | **too many** |
| **-> as Envars** | 48% | **49%** | **too few** |
| **Schema** | **51** | 62 | **1.22x less** |
| **Config** | **0** | 19 | **no contest** |


### Workload Metrics


!!! info "Benchmark System"
    Intel(R) Core(TM) Ultra 9 285H (16 CPUs exposed; 15 GiB RAM reported) / Linux<br>Go 1.26.0; Rivet source v0.42.0-10-gf59a4491 with uncommitted namespace, setup, variable and output optimizations<br>Task values retained from the v3.53.1 baseline

Rivet values are averages of three 1-second benchmark runs and include executor setup and task execution. MB denotes 1,000,000 bytes; a dash indicates no Task baseline.

| Workload | Rivet ms/op | Task ms/op | Speedup Factor (Rivet) | Rivet MB/op (allocs) | Task MB/op (allocs) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Hello World** | **0.191** | 0.243 | **1.27x faster** | **0.175** <br> (904) | 0.292 <br> (991) |
| **500 tasks, run single task** | **9.678** | 13.60 | **1.41x faster** | **8.639** <br> (120,786) | 12.69 <br> (137,203) |
| **500 tasks, run all tasks** | **109.918** | 601.34 | **5.47x faster** | **153.537** <br> (571,756) | 903.63 <br> (1,667,291) |
| **Mtime, 100 files / depth 2** | **0.690** | 1.50 | **2.18x faster** | **0.337** <br> (2,265) | 0.653 <br> (2,607) |
| **Mtime, 500 files / depth 3** | **1.759** | 2.86 | **1.63x faster** | **0.685** <br> (5,774) | 1.138 <br> (5,100) |
| **Mtime, 10k files / depth 3** | **19.347** | 30.17 | **1.56x faster** | **8.419** <br> (72,401) | 11.10 <br> (56,002) |
| **Mtime, 50k files / depth 3** | 109.240 | — | — | 39.595 <br> (352,496) | — |
| **Mtime, 10k files / depth 6** | **71.513** | 72.83 | **1.02x faster** | **17.480** <br> (132,968) | 17.81 <br> (89,701) |


!!! info "Single-Core Benchmark System"
    Intel(R) Core(TM) Ultra 9 285H (16 CPUs exposed; 15 GiB RAM reported) / Linux<br>Pinned to CPU 0 with `taskset` and `GOMAXPROCS=1`<br>Go 1.26.0; Rivet source v0.42.0-10-gf59a4491 with the same uncommitted optimizations; Task values retained from the v3.53.1 baseline


| Workload | Rivet ms/op | Task ms/op | Speedup Factor | Rivet MB/op (allocs) | Task MB/op (allocs) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Hello World** | **0.137** | 0.471 | **3.44x faster** | **0.166** <br> (890) | 0.354 <br> (1,057) |
| **500 tasks, run single task** | **12.704** | 14.687 | **1.16x faster** | **8.597** <br> (120,756) | 12.800 <br> (137,300) |
| **500 tasks, run all tasks** | **156.481** | 734.922 | **4.70x faster** | **153.980** <br> (571,680) | 978.859 <br> (1,719,994) |
| **Mtime, 100 files / depth 2** | **0.504** | 1.958 | **3.88x faster** | **0.278** <br> (2,222) | 0.693 <br> (2,601) |
| **Mtime, 500 files / depth 3** | **2.016** | 2.609 | **1.29x faster** | **0.642** <br> (5,735) | 1.118 <br> (5,109) |
| **Mtime, 10k files / depth 3** | **26.049** | 31.564 | **1.21x faster** | **7.682** <br> (72,290) | 10.631 <br> (55,946) |
| **Mtime, 50k files / depth 3** | **131.663** | 174.133 | **1.32x faster** | **38.325** <br> (352,330) | 52.458 <br> (269,492) |
| **Mtime, 10k files / depth 6** | 115.961 | **74.680** | **1.55x slower** | **16.232** <br> (132,812) | 16.516 <br> (89,563) |



### Commentary

Both Rivet and Task run quickly on the latest generation of high-performance laptops, with Rivet faster overall. Rivet's performance advantage is more pronounced on constrained systems. Its results benefit from optimizations to YAML parsing, variable handling, task execution, and other areas; these improvements affect both CPU and memory performance.

The remaining architectural limitations that contribute to unnecessary CPU and memory use are:

* **YAML parsing and Taskfile schema complexity:** This structural limitation might be addressed by simplifying the schema and migrating to a streaming YAML parser. The current parser itself does not appear to be the cause; experiments with `goccy/yaml` did not improve parsing performance.
* **Shell integration with `mvdan.cc`:** Shell operations are the second most expensive part of execution, after compilation. A different integration approach could improve performance, especially for tasks with multiple commands.