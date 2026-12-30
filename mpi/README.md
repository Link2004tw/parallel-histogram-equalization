# MPI Implementation

Distributed-memory histogram equalization with MS-MPI, built with CMake
(Release configuration) and the vendored `stb_image` / `stb_image_write`
headers. No other dependencies.

## Build

```sh
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

## Run

```bat
mpiexec -n 16 build\hpc-project-mpi.exe
```

One launch tests process counts `P` in `{1, 2, 4, 8, 16}` (up to the number
launched): a sub-communicator of the first `P` ranks is created with
`MPI_Comm_split`, and the idle ranks sleep politely on an `MPI_Ibarrier` so
they never steal CPU time from the measurement.

Each configuration runs one warm-up plus 200 timed repetitions with
`MPI_Wtime()`, and reports the **slowest process's mean time** (which includes
the scatter/gather communication, so the number is honest end-to-end).

## Algorithm (communication pattern)

1. `MPI_Scatterv` the pixels across ranks (1 byte per pixel)
2. Each rank builds a local histogram; `MPI_Allreduce` (SUM) merges them into
   the global histogram
3. The cumulative sum is itself parallel: each rank owns a block of the 256
   bins, computes its local prefix, and `MPI_Exscan` sums the block totals of
   all previous ranks into its offset
4. Each rank normalizes its bin block and `MPI_Allgatherv` assembles the full
   LUT mapping
5. Ranks remap their local pixels; `MPI_Gatherv` collects the output on rank 0

## Results (summary)

Measured on an 11th Gen Intel Core i7-11800H (8 cores / 16 threads): best
speedup over the sequential version is **1.58x - 2.05x** on the standard image
set, reached at 2-8 processes. Small images parallelize poorly at higher
process counts because the communication cost rivals the compute — the full
analysis is in `../report/`.

## Data

`Data/Input/` here is an identical copy of the root `Data/Input/` so the MPI
binary can run from its own build directory without path juggling.
