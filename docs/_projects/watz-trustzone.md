---
title: Secure WebAssembly Execution on ARM TrustZone
summary: Master's thesis. Ported the WaTZ trusted WebAssembly runtime to ARMv7-A with a full chain of trust from secure boot to remote attestation.
period: Jan 2026 – Jul 2026
tags: [TrustZone, TEE, WebAssembly, Remote attestation, Secure boot]
icon: shield
featured: true
order: 1
link: /assets/Antoine-Breton-Masters-Thesis.pdf
---

Master's thesis at the Technical University of Munich, graded **1.0 (top grade)**. I ported WaTZ, a trusted WebAssembly runtime, to a 32-bit ARMv7-A board and strengthened remote attestation by moving its signing key into an NXP SE050 secure element. The key is generated and used inside the chip, so it never enters processor memory.

The evaluation separates the cost of TrustZone isolation from the WebAssembly runtime. Secure-world execution added a median **1.5%** overhead across PolyBench kernels, while the secure element signed attestation quotes **4.43× faster** than software P-256. I also measured post-quantum cryptographic workloads inside the secure runtime.

[Read the full thesis (PDF)]({{ '/assets/Antoine-Breton-Masters-Thesis.pdf' | relative_url }}).

## What I did

- Ported the **WaTZ** trusted WebAssembly runtime to **ARMv7-A**, building the full chain of trust from
  secure boot to remote attestation.
- Rooted the attestation key in an **NXP SE050** secure element.
- Threat-modeled the normal-world / secure-world boundary and weighed security guarantees against
  performance costs.

## Results

- **1.5%** median secure-world overhead, benchmarking native vs. WebAssembly execution.
- Quote signing **4.4× faster** than software P-256.
