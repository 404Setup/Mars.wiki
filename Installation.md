# Installation Mars Server
Mars does not support TLS yet, so you should place it behind any proxy server instead of exposing Mars directly to the public network.

## Hardware Requirements
CPU: a amd64/x64_64 arch cpu

Memory: 30M+

Disk: 512M+ (Most of them are used to store databases and files, because Mars does not support third-party links)

## Setup
1. download
2. run
3. modify configuration
4. run
5. done

## Other
If it fails to run, please check whether the corresponding instruction set version is used:
- v1: The baseline. Exclusively generates instructions that all 64-bit x86 processors can execute.
- v2: v1 instructions, plus CMPXCHG16B, LAHF, SAHF, POPCNT, SSE3, SSE4.1, SSE4.2, SSSE3.
- v3: all v2 instructions, plus AVX, AVX2, BMI1, BMI2, F16C, FMA, LZCNT, MOVBE, OSXSAVE.