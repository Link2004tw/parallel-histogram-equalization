# Sequential Reference Implementation

The baseline: single-threaded histogram equalization, written twice on purpose —
as C (built by `build.bat` with MSVC) and as C++ (built by the `Makefile` with
g++). Both produce byte-identical output, which the other implementations are
checked against.

## Algorithm

1. Convert the input to 8-bit grayscale: `(R+G+B)/3`
2. Build the 256-bin histogram of the gray values
3. Build the equalization LUT: for each value `v`,
   `LUT[v] = (cum(v) * max_level) / n` where `cum(v)` is the cumulative
   pixel count up to `v` and `n` is the total pixel count
4. Apply the LUT to every pixel

## Build

Windows (MSVC, compiles the C sources):

```bat
build.bat
```

Linux (g++, compiles the C++ sources):

```sh
make        # builds build/seq and the unit tests
make test   # builds and runs the tests
```

## Usage

```text
seq <input> <output> [--max-level N] [--repeat R] [--compare ref]
    [--csv file] [--dump-gray file] [--quiet]
```

- `--repeat R` runs the computation R times and reports mean/min compute time
- `--compare ref` checks the output pixel-by-pixel against a reference image
  (exit code 2 on mismatch)
- `--csv file` appends a machine-readable timing row

`RESULT,...` lines on stdout are consumed by the benchmark scripts in
`../scripts/`.

## Unit tests

```bat
build\test_seq.exe          (Windows)
```
```sh
make run-test               (Linux)
```

Covered cases: the course brief's 4x4 worked example (exact output), a 1x1
image, an all-black image, a constant image (must map to `max_level`), a
full-range ramp, and a 512x512 random image checked against a naive
recomputation. Test fixtures live in `tests/data` and `tests/expected`.

## Benchmark scripts

- `scripts/run_seq_bench.py` — timing runs over the shared image set
- `scripts/gen_images.py`, `scripts/pgm_io.py` — image generation and PGM I/O
  for the tests
