# Abstract & Introduction

## Abstract

The expansion of human activity into cislunar space and beyond necessitates secure, anonymous communication infrastructure capable of operating under extreme latency conditions while resisting both classical and quantum adversaries. This paper presents **SpaceTor**, a novel anonymous communication architecture that extends terrestrial onion routing concepts to three-dimensional space networks with propagation delays ranging from milliseconds to hours.

SpaceTor integrates the **Spiralverse-AetherMoore** cryptographic framework with established anonymity research to deliver:

1. **3D Latency-Aware Circuit Construction**: An algorithm treating relays as points in space, minimizing expected propagation delay under anonymity and trust constraints using the Harmonic Scaling Law H(d,R)

2. **Trust-Weighted Path Selection**: A trust policy where relay compromise probability is modeled via 6-dimensional Sacred Tongues score vectors, compatible with TAPS (Trust-Aware Path Selection) algorithms

3. **Hybrid QKD+PQC Onion Keying**: Opportunistic quantum key distribution where line-of-sight optical links exist, defaulting to Kyber-1024/Dilithium post-quantum cryptography via the SCBE (Spiral Chaos-Based Encryption) engine

4. **Combat Multipath Mode**: Multiple disjoint circuits with quantified survivability under targeted relay loss and RF jamming

Our evaluation using a SaTor-style simulator demonstrates SpaceTor reduces median circuit latency by 34% compared to naive geographic routing while maintaining anonymity guarantees equivalent to terrestrial Tor.

**Keywords:** Anonymous communication, onion routing, space networks, post-quantum cryptography, delay-tolerant networking, cislunar communications, quantum key distribution, swarm satellites

---

## 1. Introduction

### 1.1 Motivation

As humanity extends its presence beyond Earth orbit, the need for secure and private communications becomes increasingly critical. The Artemis program, commercial lunar ventures, and planned Mars missions will generate communication traffic that requires protection from both state-level adversaries and the eventual threat of quantum computers capable of breaking current cryptographic standards.

The Tor anonymity network has provided privacy protection for terrestrial Internet users since 2002, routing traffic through multiple relays to obscure the relationship between communication endpoints. However, Tor's design assumes:

- **Low latency** (milliseconds to seconds)
- **Continuous connectivity** between relays
- **Two-dimensional geographic distance** as the primary routing metric
- **Classical cryptographic assumptions** (RSA, Diffie-Hellman)

None of these assumptions hold in space environments where:

- **Light-lag delays** range from 1.3 seconds (Earth-Moon) to 20+ minutes (Earth-Mars)
- **Orbital mechanics** create intermittent connectivity windows
- **Three-dimensional positioning** fundamentally changes distance calculations
- **Long mission lifetimes** require quantum-resistant cryptography today

### 1.2 Research Context

SpaceTor builds upon three established research directions:

#### SaTor: Satellite-Assisted Tor Routing
SaTor (2024) demonstrated that equipping a subset of Tor relays with satellite links can reduce tail latency without biasing path selection. Their key insight: satellite transmission between distant relays can outperform terrestrial routing for certain pairs. SpaceTor generalizes this from Earth-satellite links to arbitrary 3D coordinates with explicit light-lag budgeting.

#### TAPS: Trust-Aware Path Selection  
The TAPS framework (2017) formalized relay trust as configurable policy with TrustAll/TrustOne algorithms for circuit construction under explicit compromise-probability models. SpaceTor adopts this trust-policy interface but instantiates it with the **Langues Weighting System (LWS)** - a 6-dimensional score vector encoding trust across linguistic/semantic domains.

#### QKD-ORR: Quantum Key Distribution with Onion Routing Relay
ORR designs (2025) showed how to integrate QKD into onion-routing key exchange, falling back to PQC when QKD links are unavailable. SpaceTor applies this hybrid approach at the circuit-keying stage, treating QKD as an opportunistic upgrade wherever optical line-of-sight exists.

### 1.3 The Spiralverse-AetherMoore Framework

SpaceTor is implemented using the **Spiralverse-AetherMoore** quantum-resistant cryptographic framework, which provides:

| Component | Function | Implementation |
|-----------|----------|----------------|
| **SCBE Engine** | Core encryption/decryption | 5-axis chaos generation, CBC-like block cipher |
| **AetherMoore Geometry** | Security layer traversal | 13-layer Poincare disk transformations |
| **LWS Core** | Trust weight computation | Hebrew gematria + phonetic vectors |
| **Harmonic Scaling Law** | Entropy distribution | H(d,R) = sum(1/n^d for n in 1..R) |

The mathematical foundation combines:

```
Entropy Calculation:
E(data) = shannon_entropy(data) * (1 + H(d,R)/R)

Where H(d,R) = sum_{n=1}^{R} 1/n^d
- d = dimensional depth (1.0 < d <= 3.0)
- R = harmonic range (typically 1000)
```

### 1.4 Contributions

This paper makes the following contributions:

1. **First anonymous communication architecture** designed for cislunar and deep-space networks with explicit DTN (Delay-Tolerant Networking) integration

2. **Novel trust encoding** using the Six Sacred Tongues system for multi-dimensional relay assessment

3. **Hybrid QKD+PQC key exchange** integrated at the onion circuit level rather than just key relay

4. **Combat survivability analysis** quantifying circuit survival under adversarial relay destruction

5. **Open-source implementation** via the Spiralverse-AetherMoore framework

### 1.5 Paper Organization

- **Section 2**: Related Work (SaTor, TAPS, QKD-ORR, DTN)
- **Section 3**: System Architecture  
- **Section 4**: Swarm Network Protocol
- **Section 5**: Cryptographic Framework (SCBE, AetherMoore, LWS)
- **Section 6**: Trust and Path Selection
- **Section 7**: Combat Multipath Mode
- **Section 8**: Security Analysis
- **Section 9**: Evaluation
- **Section 10**: Conclusion

---

**Next:** [[Related-Work]] | **Home:** [[Home]]