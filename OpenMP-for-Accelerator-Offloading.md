# OpenMP for Accelerator Offloading

## [OpenMP for GPU offloading](https://enccs.github.io/openmp-gpu)
### Intro to Offloading With OpenMP
- **OpenMP** is the standard for shared memory parallel programming, enabling efficient thread-based parallel execution with minimal setup.
- **Fork-Join Model**: Code starts with a single master thread that forks additional threads when a parallel region is encountered, joining them afterward.
- **Memory Model**:
  - **Global Memory**: Accessible by all threads.
  - **Temporary View**: Thread-local cached views to reduce memory latency.
  - **Thread-Private Memory**: Separate space for thread-local variables.
- **Directives for Parallelism**: OpenMP directives (`#pragma` in C/C++, special comments in Fortran) allow for parallelism and become comments if unsupported.
- **Work-Sharing Constructs**: Tools like `parallel`, `omp for/do`, `sections`, and `tasks` distribute work across threads, with `SIMD` for vectorization.
- **Clauses for Control**:
  - **Data Sharing**: Manage variable scope with `shared`, `private`, and `reduction`.
  - **Synchronization**: Control execution with `critical`, `atomic`, `barrier`, and `nowait`.
  - **Scheduling**: Choose static, dynamic, or guided scheduling for loops.
- **Runtime Library**: Functions like `omp_get_num_threads()` assist with thread management, timing, and checking parallel regions.
- **Environment Variables**: Configure thread count, binding, and scheduling (e.g., `OMP_NUM_THREADS`, `OMP_PROC_BIND`).
- **Compilation**: Enable OpenMP with compiler flags like `-fopenmp` (GNU), `-qopenmp` (Intel).

### GPU Architecture
- **High GPU Performance**: GPUs offer greater performance than CPUs through massive parallelism and high throughput.

- **CPU vs GPU Architecture**: CPUs excel in serial processing with complex cores, while GPUs have simpler cores optimized for running thousands of parallel threads.

- **SIMD & SIMT Models**: GPUs use SIMD (Single Instruction, Multiple Data) and SIMT (Single Instruction, Multiple Threads) models to process large data sets in parallel.

- **Heterogeneous Model**: The CPU manages memory and execution, while the GPU handles parallel tasks. This CPU-GPU collaboration maximizes performance.

- **Memory Hierarchy**: GPUs have different memory types—global, shared, and registers—each with unique speeds and access patterns. Unified memory is available on some GPUs for simplified management.

- **Scalability with Blocks and Warps**: Independent thread blocks enable scalability across different GPUs, and efficient thread scheduling (warps) ensures optimal memory access.

- **Efficient Memory Access**: Proper memory access patterns, including coalesced accesses and shared memory management, are essential for GPU performance.

- **Streams and Overlapping**: Non-default streams enable overlapping data transfer and computation, reducing idle time.

- **Programming Models**: Options range from high-level frameworks (e.g., Kokkos) to directives (OpenMP) and native GPU programming (CUDA, HIP).

- **Optimization Techniques**: Strategies such as OpenMP optimize data movement and memory use, helping maximize GPU efficiency.

### GPU Offloading with OpenMP
- **Host-Device Model**: OpenMP uses `TARGET` to offload code from host (CPU) to device (e.g., GPU), managing separate memory unless unified memory is used. Data stays on the device once transferred; no host access during execution.

- **Device Execution Model**: Host-centric control: host creates device data environments, offloads target regions, manages data transfers, and cleans up.

- **`TARGET` Construct**: Manages control and data transfer between host and device, with clauses for offloading behavior (e.g., `if`, `device`, `map`).

- **Creating Parallelism on Device**: OpenMP separates offloading from parallelism creation:
     - **`TEAMS` Construct**: Creates single-threaded teams for coarse-grained parallelism, with no synchronization across teams.
     - **`DISTRIBUTE` Construct**: Distributes loop iterations across teams without thread-level worksharing.
     - **`PARALLEL FOR/DO` Construct**: Spawns threads within a team for fine-grained parallelism and enables thread synchronization.

- **Composite Directives**: Combining directives (e.g., `TARGET TEAMS DISTRIBUTE PARALLEL FOR/DO`) boosts portability and performance by allowing compilers to optimize.

- **Practical Exercise**: Use `TARGET`, `TARGET TEAMS`, `TARGET TEAMS DISTRIBUTE`, and `TARGET TEAMS DISTRIBUTE PARALLEL FOR/DO` step-by-step to explore performance impacts. 

### Data environment
- **Data Environment**:
   - Use explicit and implicit mappings to manage data transfer between host and device.
   - Understand structured (persistent data regions) and unstructured (flexible entry/exit) data regions.
- **Data Mapping**:
   - `map` clauses control how data moves between host and device: `to`, `from`, `tofrom`, `alloc`, and default (`tofrom`) manage initialization, transfer back, and allocation.
   - Implicit mappings - Scalars are `firstprivate`, non-scalars `tofrom`, and pointers are zero-length arrays.
- **Data Regions**:
   - **Structured** (`TARGET DATA`): Persistent across operations within a single block.
   - **Unstructured** (`TARGET ENTER/EXIT DATA`): Allows selective data control across different blocks.

- **TARGET UPDATE**: Synchronizes variable values between host and device, with `to` and `from` specifying direction.
- **Optimization Tips**: Use explicit mappings to reduce transfer frequency and avoid unnecessary data movement.
- **Exercises**: Practice explicit/implicit mappings, structured/unstructured regions, and optimizing transfers.
