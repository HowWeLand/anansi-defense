# Anansi Defense: Cost-Shaping Security Architecture on OpenBSD pf

**Status:** Research Program & Active Implementation — Outlined  
**License:** CC BY-SA 4.0  
**Author:** James Myint (Adversarial Baseline)  
**Contact:** [adversarialbaseline.substack.com](https://adversarialbaseline.substack.com/)  
**Related Work:** [Self-Replicating LLM Artifacts](https://doi.org/10.5281/zenodo.18654799) | [Total Languages & the Halting Problem](https://doi.org/10.5281/zenodo.18717324)

---

## Abstract

Good security sells guarantees that usually work. Great security cost-shapes an attacker into striking lower-hanging fruit. This project documents the design, implementation, and threat modeling of a security architecture built on OpenBSD pf appliances using commodity hardware, designed to make technical compromise economically irrational for sophisticated adversaries. The architecture is named for its two operating principles: Anansi defense (making engagement itself the trap — unpredictable, front-loaded cost) and aposematic signaling (honest advertisement of cost, like a poisonous frog's bright coloring, causing rational attackers to self-select out before committing resources). The goal is not invulnerability. The goal is to force the cost curve until physical coercion is cheaper than technical compromise — because that is a problem humans have been solving for generations.

---

## 1. Threat Model

### 1.1 What This Defends Against

- Targeted technical compromise by sophisticated adversaries (APT, nation-state adjacent)
- Supply chain attacks through software dependencies
- Behavioral fingerprinting and traffic analysis
- Network reconnaissance and lateral movement
- Passive surveillance through traffic metadata

### 1.2 What This Does Not Defend Against

- Physical coercion (Khashoggi scenario)
- Rubber hose cryptanalysis
- A sufficiently motivated state actor deploying human intelligence assets

This is not a failure of the architecture. This is the design boundary. The architecture's purpose is to raise the cost of technical compromise until the attacker's optimal strategy shifts from technical to physical — at which point the problem becomes a human one with thousands of years of accumulated countermeasures (tradecraft, compartmentalization, trusted couriers, safe houses).

### 1.3 The Economics

- Security is not a binary state. It is a cost function.
- The attacker performs a cost/benefit calculation: expected value of compromise vs. resources required
- This architecture manipulates the cost side of that calculation
- The security property being sold is comparative disadvantage, not invulnerability
- If engaging with this network costs more than engaging with alternatives, rational attackers go elsewhere

---

## 2. Architecture: The OpenBSD pf Mesh

### 2.1 Core Concept: Guardian Nodes

- Each non-BSD host (Windows, Linux, mixed) is protected by an OpenBSD guardian node
- All traffic in and out of the protected host flows through pf on the guardian
- The guardian nodes form a WireGuard mesh with each other — inter-node traffic is encrypted in transit
- From outside the mesh, only OpenBSD surfaces are visible. Protected hosts are invisible.

### 2.2 Network Topology

```
[Internet]
    |
[OpenBSD Guardian Node A] ── WireGuard ── [OpenBSD Guardian Node B]
    |                                           |
[Protected Host A]                     [Protected Host B]
    (Windows/Linux)                       (Windows/Linux)

All guardian nodes mesh via WireGuard.
All protected hosts reach the network only through their guardian.
```

### 2.3 The Layered Guarantee

- **Network layer:** pf blocks everything not explicitly permitted
- **Tunnel layer:** WireGuard encrypts inter-node traffic; nodes authenticate cryptographically
- **Session layer:** authpf dynamically loads/unloads firewall rules per authenticated session — access is not static, it is tied to live sessions
- **Host layer:** non-BSD hosts inherit OpenBSD's security properties without running OpenBSD
- **Reset layer:** OpenBSD's pledge/unveil, W^X, and KARL mean compromise of a guardian is non-persistent — reboot resets the attacker's progress to zero

### 2.4 The Windows Condom

- Windows host runs inside Hyper-V behind an OpenBSD VM acting as virtual router
- Windows connects only to the internal virtual switch; default gateway points at the OpenBSD VM
- pf handles NAT and filtering; pflog provides the logging feed
- Microsoft account and network access are separated from personal data by architectural boundary
- The user does not need to understand the architecture — it is invisible after initial setup

---

## 3. Hardware: Commodity as Security Primitive

### 3.1 The Commodity Thesis

- Heterogeneous commodity hardware is a security primitive
- Monoculture is a vulnerability. Identical hardware creates identical attack surfaces.
- Cash-purchased marketplace hardware has no supply chain provenance to compromise
- The attacker cannot predict the exact hardware configuration, firmware versions, or component mix
- This is not obscurity as security — it is heterogeneity as resistance to automated exploitation

### 3.2 Primary Nodes

- Topton/Cwwk/Minis Forum fanless mini PCs with Intel i226-V or i225-V dual NICs
- WiFi 6 capability on primary nodes (Intel AX200/AX210 with auditable iwx firmware)
- Dual NIC allows clean internal/external network separation without VLANs

### 3.3 Secondary Nodes

- Dell Micro form factor PCs (commodity, available used for under $100)
- Single Broadcom NIC — run wired-only behind primary nodes
- Wireless disabled entirely — removes wireless attack surface on analysis/logging nodes
- Sourced from Ray's materials testing lab surplus and local marketplace

### 3.4 The OpenBSD Virtual Switch

- OpenBSD's bridge(4) and veb(4) provide filtering bridge capability
- Every frame is inspectable — commercial managed switches cannot match this visibility
- pf rules apply at the switching layer, not just at the routing layer
- The infrastructure is fully auditable because you built it

---

## 4. Anansi Defense: Making Engagement the Trap

### 4.1 Anansi as Security Model

- Anansi does not win by being stronger. He wins by being more expensive to engage with than the return justifies.
- Applied to security: you do not just raise costs — you make the cost unpredictable and front-loaded
- The attacker cannot perform a clean ROI calculation because the engagement itself is the hazard
- Misdirection, complexity, and response unpredictability are the defensive surface

### 4.2 Implementation: Active Deception Layer

- Canary tokens deployed across the network — files, credentials, services that silently fingerprint anything that touches them
- Fake credential stores that alert on access
- Honeypot services that waste attacker time while generating forensic signal
- Reconnaissance becomes expensive because the attacker cannot trust what they observe

### 4.3 Implementation: Kernel Panic as Defense

- Anomalous input triggers kernel panic rather than graceful error handling
- Graceful errors are a gift to the attacker — they reveal what went wrong and allow iterative probing
- Panic terminates the session unconditionally, generates unambiguous forensic signal, and denies the attacker behavioral feedback
- Fuzzing the attack surface becomes extremely expensive — every probe costs a full reboot cycle
- The system is brittle by design in exactly the ways that hurt attackers most

### 4.4 Implementation: Noise Generation

- The correct defensive posture is not anonymity (hiding signal) but normality (being indistinguishable from noise)
- Cover traffic that is computationally indistinguishable from normal background activity
- The goal is to make signal extraction from the network's traffic cost more than the signal is worth
- Generating noise is cheaper than processing noise — the economics favor the defender

---

## 5. Aposematic Signaling: The Poisonous Frog

### 5.1 Honest Cost Advertisement

- Aposematism is honest signaling — the bright colors are not deception, they are accurate advertisement of cost
- The defense works partly because the attacker knows it is dangerous and self-selects out before engagement
- This addresses a different attacker profile than Anansi: sophisticated actors who can read the signal accurately

### 5.2 Implementation: Visible Hardening

- OpenBSD's reputation is itself aposematic — sophisticated attackers know what it implies
- Visible pledge/unveil enforcement, W^X, KARL randomization
- Network fingerprint that reads as hardened, non-standard, and annoying to engage with
- The goal is not to hide the architecture but to advertise its cost structure

### 5.3 The Synthesis

- Aposematic at the perimeter: broadcast honest cost signals to deter casual and automated actors
- Anansi at depth: make the interior genuinely maze-like for anyone who does not believe the warning
- Script kiddies and scanners need the frog. Sophisticated targeted actors need Anansi.
- Both models converge on the same economic outcome: engagement costs more than alternatives

---

## 6. The Drop-In Appliance: Boutique Security for Non-Technical Users

### 6.1 Target Users

- Journalists, activists, whistleblowers, high-value targets without enterprise IT support
- Anyone whose threat model includes sophisticated adversaries but whose technical skills do not include network architecture
- The gap this fills: most "high security" setups for individuals are either paranoid amateur hour or enterprise tools that do not fit the use case

### 6.2 The Hyper-V Package

- A VM image the user imports into Hyper-V (already available on any Windows Pro/Enterprise machine)
- A virtual switch configured once
- OpenBSD pf handling everything invisibly
- Cost to end user: Windows they already have, Hyper-V they already have, disk space measured in megabytes

### 6.3 The Threat Model Documentation

- Honest documentation of what this protects against and what it does not
- "This will not protect you from a Khashoggi situation. It will force the adversary to that level."
- No snake oil claims. The security is in the architecture and the economics, not in promises.

### 6.4 Reproducibility

- The entire architecture is built from commodity hardware and free software
- Any motivated person can replicate it with marketplace purchases and an afternoon
- The methodology is publishable and verifiable — no proprietary components, no trust-me claims

---

## 7. Empirical Validation Plan

### 7.1 Attack Traffic Analysis

- Deploy the mesh and collect six months of real attack traffic data
- Measure: volume, sophistication, persistence, and behavioral changes over time
- Hypothesis: the aposematic signaling causes a measurable reduction in sophisticated probing over time as the network's cost profile becomes known

### 7.2 Exfiltration Testing

- Rooted commodity Android phones instrumented to track exfiltration
- Compare: same applications run through Play Store standard path vs. through the pf mesh
- Publish methodology so others can replicate on $40 phones

### 7.3 Noise Indistinguishability

- Measure whether generated cover traffic is statistically distinguishable from genuine background traffic
- Use standard traffic analysis tools (Bro/Zeek, Wireshark, custom pf log analysis)
- If distinguishable: iterate on the noise generation until it is not

### 7.4 Conference Target

- Six months of real data, documented architecture, live demo capability
- Target venue: Chaos Communication Congress (CCC), December 2026
- "I built an antifragile OpenBSD switching fabric out of marketplace Dells because heterogeneous commodity hardware is a security primitive and here's what six months of attack traffic taught it"

---

## 8. Theoretical Connections

### 8.1 CIV and Verification Impossibility

- The architecture is designed around the premise that perfect verification is impossible (CIV framework)
- Instead of trying to prove the network is secure, it makes insecurity economically irrational
- This is the engineering response to the theoretical impossibility result

### 8.2 Thermodynamic Security

- Noise generation as entropy injection — raising the entropy of the network's observable traffic until signal extraction exceeds the Landauer cost threshold for the attacker
- The defender's energy cost for noise generation is O(n), the attacker's energy cost for signal extraction from noise is O(2^n) — asymmetric economics favoring the defender

### 8.3 Ted from Accounting

- The architecture does not require the components to be trustworthy — it requires the environment to make defection costly and failure modes observable
- This is the "institutional constraint" model applied to network infrastructure rather than human organizations
- OpenBSD nodes do not need to be perfect. They need to be replaceable, auditable, and fail loudly.

---

## Hardware Bill of Materials (Target Build)

| Component | Role | Approximate Cost |
|-----------|------|-----------------|
| Topton/Cwwk dual-NIC mini PC (x2) | Primary guardian nodes | $150-200 each |
| Dell Micro (x4) | Secondary nodes, logging, analysis | $50-100 each |
| RTX 3090 workstation (Ryzen 5000, 128GB DDR4) | AD simulation, offensive research, compute | Existing hardware (GPU from Ray) |
| Commodity managed switch | Backbone | $30-50 |
| Total estimated | | $600-1000 |

---

## Citation

```
Myint, J. (2026). Anansi Defense: Cost-Shaping Security Architecture 
on OpenBSD pf. Adversarial Baseline. 
https://github.com/HowWeLand/Anansi-Defense
```

## License

This work is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/).
