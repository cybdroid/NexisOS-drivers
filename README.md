# NexisOS GPU Driver Packages (Binary Distribution)

Official compiled and cryptographically signed binary GPU driver packages (`.ndpk`) for **NexisOS**.

## Security & Trust Model

- Every package under `packages/*.ndpk` is signed with **ECDSA P-256 / SHA-256**.
- The NexisOS kernel pins the corresponding ECDSA P-256 public key and rejects any modified, corrupted, or replayed package before loading.
- NexisOS automatically detects the primary PCI display adapter and downloads only the matching signed package in the background.

## Closed-Source Driver License

All NexisOS driver binaries in `packages/*.ndpk` are proprietary closed-source software. No NexisOS or driver source code is published in this repository.

## Third-Party Firmware Redistribution Notice (AMD)

The `rx6600.ndpk` package embeds unmodified official AMD binary GPU microcode (`dimgrey_cavefish_*.bin`) required for hardware authentication by the AMD Radeon RX 6600 (Navi 23) Platform Security Processor (PSP).

These unmodified AMD firmware binaries are redistributed strictly in binary form in compliance with AMD's official redistribution license included verbatim in [`LICENSE.amdgpu`](LICENSE.amdgpu):

- Copyright (C) 2024 Advanced Micro Devices, Inc. All rights reserved.
- Redistributed in binary form only, without modification, subject to all terms, disclaimers, and export notices in `LICENSE.amdgpu`.
