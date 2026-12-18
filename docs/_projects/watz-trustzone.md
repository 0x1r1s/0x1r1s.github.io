---
title: Secure WebAssembly Execution on ARM TrustZone
summary: I ported WaTZ to a 32-bit ARM board and moved its signing key into a dedicated chip. The chip kept the key out of processor memory and signed attestation quotes 4.43× faster.
period: Jan 2026 – Jul 2026
tags: [TrustZone, TEE, WebAssembly, Remote attestation, Secure boot]
icon: shield
featured: true
order: 1
link: /assets/Antoine-Breton-Masters-Thesis.pdf
link_label: Read the thesis (PDF)
---

For my master's thesis at the Technical University of Munich, I asked a question about small connected devices. **If someone takes over Linux on a device, how can a remote user check which code is running before sending it confidential data?**

## How the device proves what it runs

I ported WaTZ, a WebAssembly runtime, to the USB Armory Mk II, a single-core ARMv7-A board. ARM TrustZone separates Linux from a protected environment called the secure world. Inside it, WaTZ loads the WebAssembly module and computes a hash that identifies the exact code it loaded.

<figure class="thesis-figure">
  <a href="{{ '/assets/img/watz-prototype.png' | relative_url }}"><img src="{{ '/assets/img/watz-prototype.png' | relative_url }}" width="1724" height="732" alt="The verifier on the left exchanges messages with the board on the right. Only the secure world connects to the signing chip below it."></a>
  <figcaption><strong>Figure 5.1.</strong> Follow the numbered arrows. The board loads the module (1), the verifier requests proof (2), the chip signs the evidence (3), and the board returns it for verification (4).</figcaption>
</figure>

The verifier checks the signature with the device's public key and compares the reported hash with the hash of the program it expected. This check is called **remote attestation**. The signed evidence is called a **quote**.

## What changed when I moved the key

In the original design, the signing key lived in secure-world memory. I gave the secure world exclusive control of the bus to the **NXP SE050** chip. The chip generates the private key internally and returns only the signature. Even if an attacker compromises the trusted operating system, they can request signatures while they control the device, but they cannot copy the key and impersonate it later.

<figure class="thesis-figure compact">
  <a href="{{ '/assets/img/watz-signing.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/img/watz-signing.png' | relative_url }}" width="1120" height="772" alt="Mean quote signing time fell from 416.1 milliseconds in software to 93.8 milliseconds on the SE050."></a>
  <figcaption><strong>Figure 6.9.</strong> Across 100 runs, signing a quote took 416.1 ms in software and 93.8 ms on the chip. The <strong>4.43× speedup</strong> applies to the signing step alone.</figcaption>
</figure>

## Where the runtime cost comes from

I ran ten PolyBench kernels four ways. Each ran as native code and as WebAssembly, first in the normal world and then in the secure world. That let me measure the cost of isolation separately from the cost of WebAssembly.

<figure class="thesis-figure">
  <a href="{{ '/assets/img/watz-polybench.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/img/watz-polybench.png' | relative_url }}" width="1712" height="1028" alt="Across ten kernels the orange native bars stay near the baseline. The green and blue WebAssembly bars track each other closely, reaching about 2.8 times native execution time."></a>
  <figcaption><strong>Figure 6.4.</strong> The dashed line marks native execution in the normal world. Compare the green and blue bars for each kernel. Their small gap shows how little time TrustZone added to the same WebAssembly workload.</figcaption>
</figure>

Moving into the secure world added a median **1.4% for WebAssembly** and **1.5% for native code**. On this 32-bit board, most of the slowdown came from the WebAssembly runtime, which has to check memory accesses in software to keep the module inside its sandbox.

The [full thesis (PDF)]({{ page.link | relative_url }}) also covers secure boot, SQLite and post-quantum cryptography benchmarks. The thesis received **1.0**, the highest grade at TUM.
