# Zynq FFT Software Optimization

Study and benchmark notes for a 64-point radix-2 decimation-in-frequency (DIF) FFT on the Xilinx Zynq-7000 processing system.

## Overview

This course project examined how algorithm choice, compiler optimization, and data-cache configuration affect discrete Fourier transform performance on an embedded ARM platform. The implementation was executed as software on the Zynq processing system rather than as FPGA RTL.

## Platform

- Board: Digilent Zybo Z7-20
- Device: Xilinx Zynq-7000 with dual-core ARM Cortex-A9
- Development flow: Xilinx Vivado and SDK
- Implementations compared: direct DFT, C FFT, and ARMv7 assembly FFT
- Transform: 64-point radix-2 DIF FFT with six butterfly stages and output reordering

## My Scope

- Completed the final butterfly stage of the C FFT implementation.
- Verified numerical output against the direct DFT reference.
- Benchmarked the provided implementations under multiple compiler and cache configurations.
- Analyzed the effect of algorithmic complexity, optimization, and memory behavior.

The assembly implementation was part of the course framework and is included here only as a benchmark category. I do not claim authorship of that implementation.

## Algorithm

```mermaid
flowchart LR
    X[64 complex samples] --> S1[Stage 1]
    S1 --> S2[Stage 2]
    S2 --> S3[Stage 3]
    S3 --> S4[Stage 4]
    S4 --> S5[Stage 5]
    S5 --> S6[Stage 6]
    S6 --> R[Output reordering]
```

The DIF structure reduces the operation count from the quadratic direct DFT to an `O(N log N)` butterfly network.

## Benchmark Results

All values are execution time in microseconds.

| Compiler / Cache | Direct DFT | C FFT | ARM FFT | DFT-to-C-FFT speedup |
| --- | ---: | ---: | ---: | ---: |
| `-O0`, D-cache enabled | 728.358 | 58.221 | 56.823 | 12.51x |
| `-O0`, D-cache disabled | 11381.619 | 924.939 | 889.971 | 12.31x |
| `-O3`, D-cache enabled | 112.779 | 8.445 | 10.794 | 13.35x |
| `-O3`, D-cache disabled | 1095.318 | 81.723 | 113.940 | 13.40x |

The numerical comparison produced an SNR of approximately 51 dB. The strongest C result was measured with compiler optimization and the data cache enabled.

## Takeaways

- The FFT algorithm delivered more than a 12x speedup over the direct DFT in every measured configuration.
- Cache state had a larger absolute effect than the difference between the C and assembly FFT variants.
- Under `-O3` with cache enabled, the optimized C FFT outperformed the assembly benchmark in this test setup.
- Hand-written assembly is not automatically faster; scheduling, memory access, and compiler optimization all matter.

## Source Availability

Course source files, laboratory handouts, and instructor-provided assembly are intentionally not published. This repository contains only an independently written project summary, architecture diagram, and measured results.

## Related Work

- [Yongjin Kim's engineering portfolio](https://kywls405.github.io)
- [GitHub profile](https://github.com/kywls405)
