# 2. Related Work

SpaceTor synthesizes advances from four distinct research areas: satellite-assisted anonymity networks, trust-aware path selection, quantum-safe onion routing, and delay-tolerant networking. This section reviews each area and identifies the gaps SpaceTor addresses.

---

## 2.1 Satellite-Assisted Anonymity Networks

### 2.1.1 SaTor: Satellite Routing in Tor

**SaTor** (2024) represents the first systematic study of integrating satellite communications into the Tor anonymity network. The key contributions include:

**Core Methodology:**
- Equip a subset of Tor relays with dual-homing (terrestrial + satellite)
- Relays measure latency to peers via both interfaces
- Route traffic via whichever interface is faster
- No modification to Tor's path selection algorithm

**Key Findings:**
- Equipping ~1,000 top relays with Starlink achieves most benefits
- 21.8ms average latency reduction for 40%+ of circuits
- Single satellite hop sufficient for optimal latency in most cases

**Security Consideration:**
SaTor identified the risk of traffic correlation when multiple circuit hops simultaneously use satellite links (few dominant providers could observe multiple segments). Their mitigation: avoid satellite use in both entry and exit hops simultaneously.

**SpaceTor Extension:**
We generalize SaTor's Earth-orbit satellite model to arbitrary 3D coordinates including:
- Cislunar relay stations (Earth-Moon L1/L2 points)
- Lunar surface nodes
- Deep space relay satellites
- Explicit light-speed propagation delay modeling

### 2.1.2 Starlink Network Architecture

The Starlink constellation provides context for near-term satellite-assisted anonymity:

| Parameter | Value |
|-----------|-------|
| Satellites | ~6,000+ (as of 2026) |
| Orbital altitude | 550 km (LEO) |
| Inter-satellite links | Laser optical |
| Ground stations | ~40 worldwide |
| User latency | 20-40ms typical |

Starlink's bent-pipe routing (satellite relays to ground station) transitions to ISL (inter-satellite link) mesh routing, enabling paths that never touch ground between endpoints.

---

## 2.2 Trust-Aware Path Selection (TAPS)

### 2.2.1 The TAPS Framework

**TAPS** (2017) formalized the concept of trust-aware circuit construction for Tor:

**Problem Statement:**
Tor users are vulnerable to traffic correlation attacks when an adversary observes both ends of a circuit. Prior geographic-aware solutions biased path selection in exploitable ways.

**TAPS Solution:**
- Model trust as probability distribution over adversary locations
- Users express trust policies (which ASes/organizations they distrust)
- Path selection minimizes probability of adversary observing both endpoints
- Maintain behavioral indistinguishability from vanilla Tor users

**Two Deployment Strategies:**

1. **TrustAll**: All users adopt TAPS simultaneously
   - Replaces bandwidth-weighted selection entirely
   - Strongest security but requires network-wide adoption

2. **TrustOne**: Security-conscious users adopt individually
   - Must blend with vanilla Tor traffic patterns
   - Provides defense while maintaining anonymity set

**SpaceTor Integration:**
We adopt TAPS's trust-policy interface but instantiate it with the **Langues Weighting System (LWS)** from Spiralverse-AetherMoore:

```
Trust Vector T = [t_1, t_2, t_3, t_4, t_5, t_6]

Where each dimension corresponds to a Sacred Tongue domain:
- t_1 (Aelindra): Creation/origin trust
- t_2 (Kha'zul): Entropy/randomness quality  
- t_3 (Verenthis): Structural integrity
- t_4 (Nythara): Transformation fidelity
- t_5 (Solmyris): Balance/fairness
- t_6 (Drakmori): Binding/commitment
```

---

## 2.3 Quantum Key Distribution and Onion Routing

### 2.3.1 The Quantum Threat

Shor's algorithm enables quantum computers to break:
- RSA (factoring)
- ECDH/ECDSA (discrete log)
- DH key exchange

Timeline estimates suggest cryptographically-relevant quantum computers by 2030-2035. Space missions with 20+ year lifetimes must adopt quantum-resistant cryptography today.

### 2.3.2 QKD-ORR: Onion Routing Relay for QKD Networks

**ORR** (2025) proposed integrating QKD into onion routing key distribution:

**Key-Relay Model:**
- Two QKD nodes (A, D) want shared secret S
- Determine path of intermediate nodes
- Initiator encrypts S with QKD key shared with neighbor
- Each hop decrypts with previous QKD key, re-encrypts with next
- Destination receives S

**Hybrid QKD+PQC Enhancement:**
- Initiator also encrypts S with destination's PQC public key
- Intermediate nodes see doubly-encrypted ciphertext
- Protects against malicious intermediate nodes
- Falls back gracefully when QKD unavailable

**SpaceTor Application:**
We apply hybrid QKD+PQC at the circuit-keying stage:

```python
def establish_circuit_key(relay, qkd_available):
    if qkd_available and line_of_sight(relay):
        # Use QKD for key material
        qkd_key = perform_qkd_exchange(relay)
        pqc_key = kyber_encapsulate(relay.public_key)
        return hybrid_combine(qkd_key, pqc_key)
    else:
        # Pure PQC fallback
        return kyber_encapsulate(relay.public_key)
```

### 2.3.3 Satellite QKD Advances

Recent satellite QKD demonstrations:

| Mission | Achievement | Year |
|---------|-------------|------|
| Micius | First satellite QKD | 2017 |
| Micius | 1,200 km entanglement | 2017 |
| QKD microsatellite | 1.07 Mbit keys per pass | 2025 |
| Real-time SatQKD | 4.58 Mbit within single overpass | 2023 |

These demonstrate feasibility of space-based QKD for SpaceTor key exchange.

---

## 2.4 Delay-Tolerant Networking (DTN)

### 2.4.1 DTN Architecture

**DTN** addresses networks with:
- Long/variable delays
- Intermittent connectivity
- Asymmetric data rates
- High error rates

**Bundle Protocol (BP):**
- Store-and-forward at each hop
- Custody transfer ensures delivery
- Works over heterogeneous underlying networks

**Licklider Transmission Protocol (LTP):**
- Reliable transport for space links
- Handles delays from seconds to hours
- Asymmetric acknowledgment strategies

### 2.4.2 DTN in Space Communications

NASA's DTN deployment:
- International Space Station (operational)
- Lunar communications (planned for Artemis)
- Mars relay network (future)

**CCSDS Cislunar Architecture:**
- Combines IP, DTN overlays
- Supports voice, video, data
- Handles simplex/duplex links
- Scales from few to thousands of endpoints

### 2.4.3 SpaceTor DTN Integration

SpaceTor treats DTN as transport layer:

```
+------------------+
|  SpaceTor Onion  |  <- Anonymous circuit layer
+------------------+
|   DTN Bundle     |  <- Store-and-forward reliability
+------------------+
|   LTP / UDP      |  <- Link-layer transport
+------------------+
|  Physical Link   |  <- RF / Optical
+------------------+
```

Circuit construction accounts for:
- Expected bundle delivery time
- Custody transfer delays
- Contact graph scheduling

---

## 2.5 Gap Analysis

| Requirement | SaTor | TAPS | QKD-ORR | DTN | SpaceTor |
|-------------|-------|------|---------|-----|----------|
| 3D spatial routing | Partial | No | No | No | **Yes** |
| Multi-second delays | No | No | No | Yes | **Yes** |
| Trust-aware selection | No | Yes | No | No | **Yes** |
| Quantum resistance | No | No | Yes | No | **Yes** |
| Combat survivability | No | No | No | Partial | **Yes** |
| Swarm coordination | No | No | No | No | **Yes** |

**SpaceTor uniquely addresses all requirements** by synthesizing these research directions into a unified architecture.

---

**Previous:** [[SpaceTor-Abstract]] | **Next:** [[System-Architecture]] | **Home:** [[Home]]