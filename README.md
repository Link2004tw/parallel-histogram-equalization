# Histogram Equalization — HPC Project

**Live interactive demo:** [link2004tw.github.io/projects/parallel-histogram-equalization/](https://link2004tw.github.io/projects/parallel-histogram-equalization/) — live equalization on sample or uploaded images plus the benchmark charts from the report.

Grayscale histogram equalization implemented three ways and benchmarked on the
same machine and the same image set:

| Version | Folder | Parallelism | Build |
|---|---|---|---|
| Sequential | `sequential/` | — | `sequential\build.bat` (MSVC `/O2`) |
| OpenMP | `omp/` | shared-memory threads | `omp\build.bat` (`cl /clr /O2`, C++/CLI) |
| MPI | `mpi/` | distributed processes | CMake + MS-MPI (Release) |

All three read the images in `Data/Input/` (the MPI version keeps an identical
copy in `mpi/Data/Input/`), convert to 8-bit grayscale, equalize the histogram
and write `*_original.png` / `*_equalized.png` to `Data/Output/`.

See each folder's README / source for algorithm details:

- `sequential/README.md` — algorithm, worked example, unit tests, bench scripts
- `mpi/README.md` — scatter/gather design and measured speedups

## Report

`report/report.pdf` (LaTeX source in `report/`) is the full write-up: the
algorithm derivation, per-implementation design notes, the complete benchmark
tables, scaling curves (time / speedup / efficiency vs worker count), and an
honest analysis of where parallelism pays and where it does not — on these
image sizes OpenMP gains at most ~1.07x because the parallel region and
barriers cost as much as the compute, while MPI reaches ~2x. Figures live in
`report/figures/`.

## Benchmark

`scripts/run_all_benchmarks.py` builds all three versions, runs them on the
six shared images (`moon`, `clock_motion`, `camera`, `coins`, `page`, `test`),
parses their own timing output and writes the results table:

```bat
scripts\run_all_benchmarks.bat
```

or, with options:

```bat
python scripts\run_all_benchmarks.py --skip-build --mpi-procs 16 --seq-repeats 20
```

The report lands in `results/benchmark_results.md`:

- **Times per image (best configuration)** — sequential vs OpenMP vs MPI
- **OpenMP scaling** — 1/2/4/8/16 threads per image
- **MPI scaling** — 1/2/4/8/16 processes per image
- **Output identity check** — all three versions use the same grayscale
  conversion (`(R+G+B)/3`) and LUT formula, so their equalized images are
  compared pixel-by-pixel (`seq --compare`); use `--no-verify` to skip

All times are compute-only (image I/O excluded): mean of 20 runs for the
sequential and OpenMP versions, mean of 200 runs on the slowest process for
MPI (which additionally includes scatter/gather communication).

Requirements: Visual Studio with the C++ workload (MSVC), Microsoft MPI,
Python 3 (standard library only). The OpenMP version is a C++/CLI app; pass
`--no-gui` to `omp\build\omp.exe` to run it headless (the benchmark script
does this automatically). Without the flag it also opens a WinForms window
showing original vs equalized images.

## Author

**Fady Joseph Sidhom** — Computer Engineering, Ain Shams University.
Part of the [portfolio](https://github.com/Link2004tw) showcase.
