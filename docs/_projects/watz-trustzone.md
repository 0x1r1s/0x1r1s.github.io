---
title: Secure WebAssembly Execution on ARM TrustZone
summary: Master's thesis. Ported the WaTZ trusted WebAssembly runtime to ARMv7-A with a full chain of trust from secure boot to remote attestation.
period: Jan 2026 – Jul 2026
tags: [TrustZone, TEE, WebAssembly, Remote attestation, Secure boot]
icon: shield
featured: true
order: 1
---

Master's thesis at the Technical University of Munich, graded **1.0 (top grade)**.

## What I did

- Ported the **WaTZ** trusted WebAssembly runtime to **ARMv7-A**, building the full chain of trust from
  secure boot to remote attestation.
- Rooted the attestation key in an **NXP SE050** secure element.
- Threat-modeled the normal-world / secure-world boundary and weighed security guarantees against
  performance costs.

## Results

- **1.5%** median secure-world overhead, benchmarking native vs. WebAssembly execution.
- Quote signing **4.4× faster** than software P-256.
