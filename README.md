# Hey, I'm Nikhil Kaushal 👋

**Software Engineer | High-Performance Computing & Distributed Systems**

Java · Python · C++ · CUDA · Nsight Compute · OpenMP · MPI · Linux · AWS · Docker · Distributed Systems · Performance Engineering

I’m a software engineer with experience building **backend systems, cloud-native services, distributed applications, and applied AI systems**, and I’m now expanding that foundation into **high-performance computing, parallel programming, GPU systems, and compute infrastructure**.

My professional background includes **Java, Python, Spring Boot, AWS, Docker, event-driven systems, concurrency, and AI workloads**, while my current hands-on work focuses on **C++, CUDA, Nsight Compute profiling, OpenMP, MPI, cache-aware optimization, Linux, and performance benchmarking**.

I’m particularly interested in the intersection of **HPC software, distributed compute, GPU infrastructure, and AI inference systems**.

[Portfolio](https://nkaushal99.github.io/) · [LinkedIn](https://www.linkedin.com/in/kaushalnikhil99) · [Email](mailto:kaushalnikhil99@gmail.com)

## Current focus: HPC & systems

- **Parallel programming:** C++17, OpenMP threading, MPI rank-based decomposition, reductions, and collective communication.
- **GPU performance engineering:** CUDA kernel optimisation (shared-memory tiling, memory layouts, ILP), Nsight Compute profiling, benchmarking and numerical validation.
- **Performance engineering:** loop reordering, memory locality, cache blocking, benchmarking and scalability comparisons.
- **Linux & infrastructure:** Linux administration (RHCSA certified); interested in cluster operations, scheduling, observability and GPU server infrastructure.
- **Next frontier:** heterogeneous compute, GPU infrastructure and AI inference systems.

### Featured GPU project: [CUDA N-Body Simulator](https://github.com/nkaushal99/cuda-nbody)

All-pairs gravitational N-body simulation in CUDA C++, built through a CPU reference and validation, then optimised variant by variant — naive → shared-memory tiled → refined reciprocal square root → AoS/float4/SoA layouts → block-size tuning → loop unrolling → independent-accumulator ILP — with NVIDIA Nsight Compute profiling at each step.

- **1.74× faster** than the naive kernel at 32,768 particles on an RTX 3050 laptop GPU (45.4 ms → 26.0 ms median over 3 steps; ~9 ms per timestep at 512 threads/block).
- Profiling showed an instruction-bound kernel: 82.75% SM throughput vs 0.13% DRAM throughput; float4 layout cut excessive global-memory sectors from 44% to ~0%.
- Numerical study included: timestep refinement cut max sampled total-energy drift to 0.44%; repo carries benchmark/profiling reports and a 1,024-particle simulation animation.

### Featured HPC project: [Parallel Matrix Engine](https://github.com/nkaushal99/parallel-matrix-engine)

Built five stages of C++17 matrix multiplication to isolate the effects of memory access, cache locality and parallel execution: **naive → loop-reordered → cache-blocked → OpenMP → MPI**. Includes CMake builds, benchmark collection, repeat-run summaries, plots, and numerical-result checks.

| Implementation | Configuration | Reported median (512×512) | Relative to naive |
| --- | --- | ---: | ---: |
| Naive | 1 worker | 2285.159 ms | 1.00× |
| Loop-reordered | 1 worker | 1593.818 ms | 1.43× |
| Cache-blocked | 32×32 tiles, 1 worker | 1463.679 ms | 1.56× |
| OpenMP | 2 threads | 680.567 ms | 3.36× |
| MPI | 2 ranks | 577.418 ms | 3.96× |

*Reported project measurements: 110 runs per variant. The OpenMP/MPI figures reflect their documented environments; they are not a controlled, hardware-equivalent MPI-vs-OpenMP comparison. See the [project README](https://github.com/nkaushal99/parallel-matrix-engine#readme) for methodology and plots.*

## Production engineering experience

I bring practical experience in **distributed backend and AI systems**, including resilience, asynchronous coordination, workload processing and cost-aware execution:

- Developed a production **multi-agent orchestration platform** handling **10K+ weekly requests**, with routing, validation, guardrails and multi-step workflow control.
- Built event-driven **RAG ingestion infrastructure** for parsing, chunking, indexing and stateful failure recovery.
- Developed an asynchronous **LLM-as-Judge evaluation pipeline**, reducing evaluation cost **50%** using batch inference.
- Improved sentence-level TTS throughput **3×** while lowering inference cost **70%** through batched parallel synthesis.
- Designed SQS FIFO and DynamoDB concurrency controls to preserve ordering and prevent lost updates.

**Relevant bridge:** the same engineering disciplines—measuring throughput, handling concurrency, controlling resource use, and building reliable distributed services—also matter when moving from application-level distribution to HPC and AI compute infrastructure.

## Selected systems and AI projects

| Project | What it demonstrates |
| --- | --- |
| [CUDA N-Body Simulator](https://github.com/nkaushal99/cuda-nbody) | **Primary current project:** CUDA C++, Nsight Compute, kernel optimisation, benchmarking and numerical validation; 1.74× vs naive at 32,768 particles |
| [Parallel Matrix Engine](https://github.com/nkaushal99/parallel-matrix-engine) | C++, OpenMP, MPI, cache locality, performance optimization and benchmarking |
| [Perf Ninja: Loop Interchange 1](https://github.com/dendibakh/perf-ninja/blob/633bd7b0caa0165652396cd9273f4c885a2d3d28/labs/memory_bound/loop_interchange_1/approach.md) | C++ cache locality, Intel VTune, and annotated assembly. Runtime: 584 ms → 57 ms on the course’s Linux CI benchmark. |
| [Perf Ninja: Loop Interchange 2](https://github.com/dendibakh/perf-ninja/blob/8923e1b58300d2c8cb2539a25e0645e9cd04a862/labs/memory_bound/loop_interchange_2/approach.md) | Profiled C++ Gaussian blur with Intel VTune, made pixel reads contiguous, and reused one row of sums. Local runtime: 273 ms → 18 ms; course CI passed on Linux and Mac. |
| [Perf Ninja: Loop Tiling 1](https://github.com/dendibakh/perf-ninja/blob/e5afed8d162470ff420e887c5f15e9868ac3e98f/labs/memory_bound/loop_tiling_1/approach.md) | Profiled a 2,000 × 2,000 C++ matrix transpose with Intel VTune and benchmarked five tile sizes. A 64 × 64 tile cut local median CPU time from 10.3 ms to 4.25 ms (2.42× speedup). |
| [Perf Ninja: False Sharing](https://github.com/dendibakh/perf-ninja/blob/58617b72d254546669e81d4eda967cbdbdf4771b/labs/memory_bound/false_sharing_1/approach.md) | Separated per-thread OpenMP atomic counters onto distinct cache lines. Local runtime: 205.58 ms → 29.61 ms (6.94× speedup). Course validation and benchmarks passed on Linux and macOS. |
| [Perf Ninja: Data Packing](https://github.com/dendibakh/perf-ninja/blob/8a6b4933b50c6677df66e05cbd2253313a0eb917/labs/memory_bound/data_packing/approach.md) | Packed a C++ struct from 40 to 12 bytes on GCC using bit-fields and narrower types, so shuffling and sorting moved fewer bytes and more elements fit in cache. Local validation passed; the 10.5 ms median CPU time was ~3.47× faster than the 36.46 ms saved baseline (indicative comparison). |
| [Perf Ninja: Function Inlining](https://github.com/dendibakh/perf-ninja/blob/f5b678e264705edc41873441e9509ee7f555ffe2/labs/core_bound/function_inlining_1/solution.cpp) | Replaced C library `qsort` with `std::sort` and an inlineable C++ comparator, removing an opaque callback boundary and enabling compiler optimization. |
| [Perf Ninja: Vectorization 1](https://github.com/dendibakh/perf-ninja/blob/3c4d238847335213965c453fab45c279022034b1/labs/core_bound/vectorization_1/approach.md) | Reorganized 16 independent sequence alignments into SIMD-friendly lanes; inspected AVX2 packed integer arithmetic. Local median CPU time: 1,082.98 µs → 656.00 µs (1.65× faster). |
| [Perf Ninja: Vectorization 2](https://github.com/dendibakh/perf-ninja/blob/114b3f8e3a2e531068a7fe0e1cbf3d160c872f59/labs/core_bound/vectorization_2/approach.md) | Restructured a checksum to defer carry folding, allowing auto-vectorization. Local median CPU time: 31.74 µs → 2.83 µs (11.2× faster). |
| [VibeSense Agent](https://github.com/nkaushal99/vibesense-agent) | Applied AI agent integrating live signals with downstream services |
| [One RAG](https://github.com/nkaushal99/one-rag) | RAG experimentation, document retrieval and AI data pipelines |

## Technology

**HPC / systems (hands-on):** C++17 · CUDA · Nsight Compute · OpenMP · MPI · CMake · Linux · cache-aware optimization · benchmarking  
**Backend / distributed systems (professional):** Java · Python · Spring Boot · Kafka · SQS · DynamoDB · REST · microservices · fault tolerance  
**AI / cloud (professional):** Python · LangGraph · RAG · LLM evaluation · AWS · Docker  
**Currently developing:** GPU systems · Linux server operations · cluster management

## Education & credentials

- B.E. Computer Engineering — Thapar Institute of Engineering & Technology, CGPA 9.3
- AWS Certified Developer – Associate (2026–2029)
- AWS Certified Solutions Architect – Associate
- **Red Hat Certified System Administrator (RHCSA)**

---

**Interested in:** HPC software engineering · distributed compute systems · GPU infrastructure · Linux systems engineering · AI inference systems.

I value measurable performance improvements and reliable systems, and I document both what works and what still needs validation.
