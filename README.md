# StencilMorph

StencilMorph is a representation-aware execution approach for fixed-coefficient, low-rank two-dimensional stencils on distributed CPUs.

It combines three optimizations:

- **Equivalent Low-Rank Factorizations:** Constructs equivalent factor representations with structural zeros to eliminate unnecessary arithmetic operations.
- **SIMD Streaming:** Accumulates horizontal contributions directly into rolling output-row states without materializing large intermediate arrays.
- **MPI Temporal Blocking:** Combines batched halo exchanges, tapered computation regions, and reusable row windows to reduce communication and redundant computation.

## Requirements

The experimental environment described in the paper includes:

- C++17
- GCC 11.2.0
- Open MPI 4.1.2
- Intel Xeon Gold 6132 CPUs with AVX-512 support

## Build and Run

Build instructions and example MPI execution commands will be provided with the source release.

## Experiments

The evaluation covers 18–252 MPI processes and grid sizes up to 32768 × 32768.

The primary workload uses a rank-two 7 × 7 stencil over 30 time steps.

The experiments investigate execution performance, strong and weak scaling, equivalent factor representations, SIMD layouts, temporal blocking, and row-window reuse.
