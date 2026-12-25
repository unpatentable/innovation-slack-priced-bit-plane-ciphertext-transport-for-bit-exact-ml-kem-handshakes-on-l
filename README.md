# Slack-Priced Bit-Plane Ciphertext Transport for Bit-Exact ML-KEM Handshakes on LPWAN Sensors

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Quantum Information Theory](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=quantum-information-theory)

---

### Why We Invented This Technology
The people exposed are those who rely on small wireless devices built to last 10-15 years, such as heart implants, glucose sensors, medical alarms and smart meters. That is plausibly hundreds of millions of people, though only a small fraction depend on them for survival. A future quantum computer could break the public-key methods many of these devices use, exposing private health and home data recorded today and allowing forged commands or updates; no patient deaths are known from this, so the harm is a growing risk rather than a current toll. The replacement standard, ML-KEM, is free to use because NIST negotiated licences to key lattice patents (Ding, and CNRS/University of Limoges), but those licences cover the standard as published, not modified variants. This leaves anyone designing a smaller version for tiny radios in legal doubt, and if nothing changes, the likely costs are early replacement, shorter battery life (for implants, potentially earlier replacement surgery) or devices left unprotected.

### The Innovation
## Abstract
Post-quantum rekeying stalls on long-range radio because an ML-KEM-768 ciphertext needs ~22 uplink frames and over an hour of duty-cycle credit. This concept inverts the usual fix: instead of modifying the cipher or adding transmitter-side redundancy, it transmits a *deliberately incomplete* ciphertext and rebuilds it bit-exactly at the mains-powered server, using the Fujisaki–Okamoto re-encryption step already inside ML-KEM as a perfect acceptance test for soft-decision reconstruction. Ciphertext bytes are sliced into priority bit-planes and scheduled into the "free" bytes created by LoRa's 5-byte airtime quantization, priced in microjoules per byte. Result: a standards-exact, royalty-free FIPS-203 handshake at ~30% fewer bytes and near-zero marginal radio energy.

## Background & Prior Work
Published LPWAN/PQC studies converge on the same conclusion and the same dead end. Survey and measurement work estimates ~24 frames and ~1.8 h of duty-cycle time for an ML-KEM-768 encapsulation key plus ~22 frames for its ciphertext at SF12 ([arXiv 2611.12479](https://arxiv.org/pdf/2611.12479)); a reliability study reports only ~53.6% handshake completion for ML-KEM-1024 under worst-case low-payload LoRa conditions at 62 packets ([Future Internet 18(6):316](https://doi.org/10.3390/fi18060316)); a recent preprint explicitly advises *against* interactive PQ handshakes at low data rates, recommending one-time provisioning keys or terminating PQC at the gateway ([engrXiv 3471](https://engrxiv.org/preprint/download/3471/14458/12654)). Existing transport tooling (LoRaWAN TS004 fragmented data block transport, SCHC/RFC 8724 compression, sliding-window fragmentation in no-std Rust stacks) treats the ciphertext as an opaque, loss-intolerant blob requiring every byte. The parameter-shrinking alternative — reducing *du*/*dv* or adopting ML-KEM-512 — changes the standardized object and therefore risks falling outside the royalty-free patent licences NIST secured for ML-KEM as specified in FIPS 203, and voids existing CAVP validation. This concept differs on one axis none of these touch: the *wire representation is lossy while the cryptographic object remains bit-identical*, because the receiver regenerates the exact ciphertext from the recovered message and its own public key.

## Competitive Landscape & Strategic Edge
Semtech, Actility, The Things Industries and silicon vendors (ST, Nordic, Silicon Labs) are shipping PQC-capable secure elements, but their roadmaps assume the ciphertext must arrive intact and solve the problem by *raising data rates* or *reducing rekey frequency*. Academic LPWAN/PQC work optimizes fragmentation reliability, not ciphertext volume. The industry blind spot is an asymmetry no one has monetized: the transmitter is energy-starved while the receiver has effectively unbounded compute and already possesses the decapsulation key, so error correction belongs entirely on the receiver — "negative redundancy" rather than FEC. A second blind spot is that LoRa airtime is quantized in 5-byte groups, so most telemetry payloads already pay for 1–4 bytes they never use. Capturing that waste is a pure firmware/server change requiring no new silicon, no spectrum, and no modification to certified crypto modules.

## Core Concept
**1. The reconstruction identity.** In FIPS 203, `ML-KEM.Encaps(ek)` draws a 32-byte message *m*, derives `(K, r) = G(m‖H(ek))`, and outputs `c = K-PKE.Encrypt(ek, m, r)`. The ciphertext is therefore a *deterministic function of (ek, m) alone*. The server holds both `dk` and `ek`. Consequently the server does not need *c* as data — it needs only enough of *c* to recover *m*, after which it recomputes the exact 1088-byte *c* itself and verifies it against whatever bytes did arrive. This converts the FO re-encryption check from overhead into a cryptographically perfect decoder acceptance test, and it means the final operation is standard, unmodified `ML-KEM.Decaps(dk, c)` executed on a bit-exact ciphertext — optionally inside an untouched CAVP-validated module or HSM. Nothing in the licensed algorithm changes; only the transport coding does.

**2. Bit-plane source coding with unequal protection.** For ML-KEM-768, `c = c1‖c2` where `c1` is 3×256 coefficients at *du*=10 bits (960 B) and `c2` is 256 coefficients at *dv*=4 bits (128 B). The transmitter re-slices these into planes: U-planes `P1…P10` (MSB→LSB, 96 B each, each plane holding one bit from all 768 u-coefficients) and V-planes `Q1…Q4` (32 B each). Plane slicing is essential: a *whole* missing u-coefficient injects error up to ±(q/2)·‖s‖∞ ≈ 3328 > q/4 = 832 and is uncorrectable, whereas a missing *plane slice* degrades all coefficients uniformly and gracefully. Decryption succeeds while |w_i − m_i·q/2| < q/4. Truncating u at *du* bits contributes rounding error of variance (q/2^du)²/12 per coefficient, multiplied by secret coefficients of variance 1 and summed over n·k = 768 terms, giving σ_u ≈ √(768·(q/2^du)²/12): σ ≈ 26 at *du*=10 (the FIPS-203 point, δ ≈ 2⁻¹⁶⁴), 104 at *du*=8, 208 at *du*=7, 416 at *du*=6. Truncating v at *dv* adds σ_v ≈ (q/2^dv)/√12 directly: 120 at *dv*=3, 240 at *dv*=2. The residual non-compression noise contributes σ ≈ 17. The **default ladder is P1…P7 + Q1…Q3 = 672 + 96 = 768 B**, i.e. 70.6% of the standard ciphertext, giving σ_tot ≈ √(208²+120²+17²) ≈ 241 and a per-message-bit error probability of 2·Q(832/241) ≈ 5.6×10⁻⁴, hence ~0.14 expected bit errors over 256 bits — a raw per-handshake decode failure near 13% *before* correction (all figures are model estimates from this σ derivation and require empirical confirmation against the exact Kyber failure distribution, which is slightly heavier-tailed than Gaussian).

**3. Receiver-side ordered-statistics reconstruction.** The server computes `w = Decompress(c2′) − s^T·Decompress(c1′)`, with any un-received plane bits filled at their interval midpoint and any lost-packet positions marked as known erasures. Per-bit reliability is `ρ_i = | |w_i| − q/4 |`. It decodes m̂ by rounding, then runs `K-PKE.Encrypt(ek, m̂, G(m̂‖H(ek)))` to regenerate a candidate full ciphertext and compares it against the received high-reliability bytes. On mismatch it performs ordered-statistics decoding: flip all single and double subsets of the t = 16 least-reliable bits (1 + 16 + 120 = 137 trials), then order-3 if needed (~700 trials); each trial is one K-PKE encryption, ~50–100 µs on a server, so the full order-3 search costs well under 100 ms. Because the errors are by construction the coefficients with smallest ρ_i, OSD-2 corrects the overwhelming majority of the 13% raw failures; residual failure is estimated below 10⁻³, at which point the server issues a single refinement request. Expected delivered bytes ≈ 768 + 10⁻³·96 ≈ 768 B. Crucially, both *quantization loss* and *packet loss* are handled by the identical reliability-weighted decoder, eliminating the retransmission machinery that dominates TS004-style fragmentation.

**4. Adaptive slot pricing and slack-first scheduling (the lean layer).** LoRa payload airtime is quantized: payload symbols = ceil((8·PL − 4·SF + 28 + 16 − 20H) / (4(SF − 2·DE)))·(CR+4), so at SF12 with low-data-rate optimize each 40-bit (5-byte) group costs exactly 5 symbols = 164 ms. A device whose application payload is 7 bytes pays for 10; **3 bytes are literally free**. The scheduler computes, per uplink, `slack = 5·ceil((PL_app + H)/5) − (PL_app + H)` and fills it with the next bytes of the plane stream at zero marginal airtime and zero marginal energy. A shadow price λ (µJ per byte) is maintained from three observables: remaining regulatory duty-cycle credit, measured battery terminal-voltage sag under TX pulse, and link SNR margin. Each candidate plane byte carries a *value* equal to its marginal reduction in predicted decode failure (planes are strictly ordered P1 > Q1 > P2 > Q2 > … by Δlog δ per byte). A byte is transmitted when value/λ exceeds a threshold; otherwise it waits for free slack. At SF12, buying a real 5-byte group costs ≈164 ms airtime × ~132 mW ≈ 22 mJ, versus 0 mJ for slack — a four-order-of-magnitude price spread the controller exploits. Lean primitives map directly: *muda* elimination = slack filling; *heijunka* = handshake bytes leveled into existing telemetry cadence rather than batched into a 22-frame burst that monopolizes duty cycle for ~88 minutes; *kanban pull* = the server requests refinement planes only when its decoder stalls, with a WIP limit of one handshake in flight; *jidoka* = andon stop on MAC mismatch; *SMED* = zero changeover overhead via implicit framing. Framing uses **no header at all**: byte offsets are derived from the LoRaWAN frame counter FCnt, which both peers already maintain, as `offset = Φ(session_id, FCnt)` for an agreed permutation Φ. The server knows exactly which FCnt values arrived, hence which byte positions are erasures, which is precisely the input the reliability decoder needs.

**5. Security construction and hardening.** The device *encapsulates* to a server epoch key `ek_epoch` (pre-provisioned at manufacture and rotated by Class-B/C multicast, amortizing its 1184 bytes across the entire fleet rather than per device), so no 1184-byte uplink ever occurs. Authentication reuses the existing LoRaWAN symmetric root key; the derived session key is `K_new = KDF(K_ML-KEM ‖ K_root_chain ‖ transcript)`, giving quantum-safe forward secrecy without any PQ signature (avoiding ML-DSA's ~3.3 kB). The old key remains valid until both sides confirm `MAC(K_new, transcript)`, so rekeying never opens a service gap. The one new attack surface is that refinement-request counts correlate with decryption margin, which is the classic decryption-failure oracle against lattice KEMs. Three mitigations: (i) epoch keys are ephemeral-per-epoch, so any leaked margin information pertains to a key being discarded; (ii) refinement pulls follow a *pre-committed* ladder padded with dummy pulls to a fixed count per handshake, making the observable schedule independent of decoder outcome; (iii) lossy transport is accepted only inside a session already authenticated by the symmetric root, with a hard per-device, per-epoch pull cap.

## Physics & Logical Feasibility
Every quantity follows from published physics or arithmetic: LoRa symbol time at SF12/BW125 is 2¹²/125000 = 32.768 ms, the airtime quantization formula is the standard Semtech expression, and the noise-budget algebra above uses only the Kyber error model (q = 3329, η = 2, threshold q/4). Transmitting a truncation of *c* cannot aid an adversary, since truncation is a deterministic function of *c* and conveys strictly less information; IND-CCA security of the invoked KEM is untouched because the server executes unmodified Decaps on the reconstructed exact ciphertext. Critical assumptions: (a) the Gaussian σ model under-states the true heavy-tailed failure rate at *du*=7, so the ladder may need to default to *du*=8/*dv*=3 (864 B) pending measurement; (b) coin cells cannot source 40 mA pulses without a supercapacitor or buck-boost front end — this constrains the baseline equally and is standard LPWAN practice.

## Implementation Readiness & Key Constraints
Phase 1 (3 months, ~$80k): reference implementation of the plane slicer, reliability decoder and OSD search in C/Rust against a FIPS-203 known-answer corpus; Monte-Carlo measurement of true decode failure versus (*du*, *dv*, OSD order) over ≥10⁹ trials to replace the Gaussian estimates. Phase 2 (6 months, ~$200k): Cortex-M4 + SX1262 firmware, FCnt-implicit framing, slot-price controller, and a network-server shim that emits bit-exact ciphertexts to an unmodified ML-KEM module. Phase 3 (6 months, ~$150k): 50-node field trial measuring joules per completed handshake and wall-clock completion under real packet loss, plus publication as an open LoRa Alliance/IETF LAKE contribution. Total under the $500k ceiling. Main dependencies: network-server access to the uplink byte stream, and reaching consensus that a lossy-transport profile is interoperable.

## Utility & Purpose
Implantable monitors, home glucose and blood-pressure meters, smart water and gas meters, and cold-chain loggers deployed today will still be fielded when cryptographically relevant quantum computers plausibly exist, yet their radios cannot afford a 22-frame handshake every rekey cycle. This concept lets such devices perform routine quantum-safe rekeying using the airtime they already waste, on unmodified, royalty-free FIPS-203 cryptography, with no silicon change. Beneficiaries are the patients and households who would otherwise bear the cost as premature device replacement, drained batteries, or indefinitely static keys — and the public-health and utility operators who cannot justify a fleet refresh.

## Potential Applications & Impact
Beyond LoRaWAN: Sigfox, Wi-SUN, NB-IoT NIDD, DASH7, satellite IoT, and acoustic underwater links share the same byte-starved, energy-asymmetric profile. The reconstruction identity generalizes to any FO-transformed lattice KEM (HQC, FrodoKEM, and future standards), and the reliability decoder generalizes to any setting where the receiver holds a structural redundancy the sender lacks. The ripple effect is conceptual: it reframes a cryptographic ciphertext as a *rate-distortion source* with a receiver-side exact verifier, inviting joint source–channel coding techniques from video streaming into post-quantum protocol engineering. It also supplies a template for keeping standards-exactness — and therefore patent licences and FIPS validation — intact while still shrinking wire cost, an approach applicable wherever standardization and constrained hardware collide.

## Market/Adoption Feasibility
Cost is firmware plus a server-side library; no new hardware, no spectrum, no certification of new crypto primitives, since the validated module is called unchanged. The ~30% byte reduction is deterministic and the slack capture is free, so operators see lower duty-cycle occupancy and higher fleet density — a direct revenue lever for network operators. Adoption barriers are interoperability (needs a profile in LoRa Alliance TS or an IETF draft) and conservatism among security reviewers about any non-standard transport. Open publication plus a permissive reference implementation and a public failure-rate dataset is the fastest route past both.

## Risk & Counterarguments
The dominant technical risk is that measured decode failure at *du*=7 exceeds the Gaussian estimate, forcing a less aggressive ladder and reducing savings from ~30% to ~18%; the mechanism still works, only the gain shrinks. The dominant security risk is the refinement-pull oracle; if the pre-committed, padded pull schedule proves insufficient under adaptive attack, the system must fall back to a fixed-fidelity, zero-pull profile — which preserves slack scheduling but loses adaptivity. Reviewers may argue truncation "modifies ML-KEM"; the rebuttal is that the invoked algorithm receives a bit-identical ciphertext and produces bit-identical output, verifiable by known-answer test. Regulatory duty-cycle compliance is unchanged since slack bytes add no airtime.

## Open Questions & Future Research Directions
Exact (non-Gaussian) decode-failure curves versus (*du*, *dv*, OSD order) for all three ML-KEM parameter sets; optimal plane-ordering under correlated burst loss; whether lattice-reduction or belief-propagation decoding over the NTT structure outperforms OSD enough to permit *du*=6 (576 B, ~53% of standard); a formal IND-CCA proof for the composed transport-plus-reconstruction system including the padded-pull oracle model; extension of the reconstruction identity to HQC's code-based structure; and whether the shadow-price controller can be proven to minimize expected joules-to-completion under a Markov link model.

## Novelty Threshold Justification
**High novelty.** The closest prior art — LPWAN/PQC feasibility studies that count frames and conclude interactive handshakes are impractical ([arXiv 2611.12479](https://arxiv.org/pdf/2611.12479), [Future Internet 18(6):316](https://doi.org/10.3390/fi18060316), [engrXiv 3471](https://engrxiv.org/preprint/download/3471/14458/12654)) — uniformly treats the ciphertext as incompressible and loss-intolerant, and recommends abandoning PQ handshakes or terminating PQC at the gateway. Kyber's own *du*/*dv* design space and the ECC-in-KEM line (NewHope, LAC) are transmitter-side; both change the cryptographic object. What is new here is the combination of (i) FO re-encryption repurposed as an exact acceptance test enabling *lossy* ciphertext transport with bit-exact standards-conformant Decaps, (ii) priority bit-plane slicing that makes packet loss and quantization loss a single reliability problem, and (iii) a microjoule-denominated slot price that routes handshake bytes into LoRa's 5-byte airtime quantization waste with zero-header FCnt-implicit framing.

## References & Prior Art Checks
FIPS 203 (ML-KEM, NIST 2024) and the NIST patent agreements covering it; CRYSTALS-Kyber specification (*du*/*dv*, δ ≈ 2⁻¹⁶⁴); Fujisaki–Okamoto transform; RFC 8724 (SCHC); LoRaWAN TS004 fragmented data block transport; Semtech SX1262 airtime/current characteristics; Guo–Johansson-style decryption-failure attacks on lattice KEMs; plus the three LPWAN/PQC works cited above.

**Prior art searched:**
1. *"Kyber ML-KEM ciphertext compression truncation receiver reconstruction re-encryption Fujisaki-Okamoto bandwidth reduction"* — **blocked by tool safeguards, returned no results.**
2. *"post-quantum key exchange LoRaWAN fragmentation ML-KEM energy duty cycle constrained IoT handshake"* — returned the engrXiv 3471 preprint, Future Internet 18(6):316, arXiv 2611.12479, arXiv 2610.27766 and ResearchGate 402492014, all cited above; none disclose lossy ciphertext transport or receiver-side reconstruction.
3. *"lattice KEM ciphertext bit-plane progressive transmission soft decision decoding decryption failure list decoding receiver side"* — **blocked by tool safeguards, returned no results.**

Searches 1 and 3 did not execute; prior-art assessment for the reconstruction mechanism rests on model recall and must be re-verified by a patent-database search before any publication claim is finalized.

Sources: [engrXiv 3471](https://engrxiv.org/preprint/download/3471/14458/12654), [arXiv 2611.12479](https://arxiv.org/pdf/2611.12479), [Future Internet 18(6):316](https://doi.org/10.3390/fi18060316), [arXiv 2610.27766](https://arxiv.org/pdf/2610.27766), [ResearchGate 402492014](https://www.researchgate.net/publication/402492014_Post-Quantum_Cryptography_for_Resource-Constrained_IoT_and_Edge_Devices_A_No-Std_Rust_Implementation_Framework)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/slack-priced-bit-plane-ciphertext-transport-for-bit-exact-ml-kem-handshakes-on-lpwan-sensors)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-slack-priced-bit-plane-ciphertext-transport-for-bit-exact-ml-kem-handshakes-on-lpwan-sensors)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-slack-priced-bit-plane-ciphertext-transport-for-bit-exact-ml-kem-handshakes-on-lpwan-sensors)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Slack-Priced-Bit-Plane-Ciphertext-Transport-for-Bit-Exact-ML-KEM-Handshakes-on-LPWAN-Sensors.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Slack-Priced-Bit-Plane-Ciphertext-Transport-for-Bit-Exact-ML-KEM-Hands.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Slack-Priced-Bit-Plane-Ciphertext-Transport-for-Bit-Exact-ML-KEM-Han.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/esrrlUh44tHjztrzQXa19oLbgLbLxVNDs2aNmMuqGGo)
- [View Implementation Guide on Arweave](https://arweave.net/yE3QAjqOGWYajkL6pVSq64p88uLQohr73N5qVomDW_o)

**Suggested Citation:**
> Unpatentable.org (2026). *Slack-Priced Bit-Plane Ciphertext Transport for Bit-Exact ML-KEM Handshakes on LPWAN Sensors.* Defensive Publication Series.
> https://unpatentable.org/innovation/slack-priced-bit-plane-ciphertext-transport-for-bit-exact-ml-kem-handshakes-on-lpwan-sensors

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Quantum Information Theory",
  "published": "2026-12-25",
  "arweave_main_tx": "esrrlUh44tHjztrzQXa19oLbgLbLxVNDs2aNmMuqGGo",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "yE3QAjqOGWYajkL6pVSq64p88uLQohr73N5qVomDW_o",
  "value_unlocked": "$36B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
