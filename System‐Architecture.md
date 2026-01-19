# 3. System Architecture

This section presents the complete SpaceTor architecture, integrating the Spiralverse-AetherMoore cryptographic framework with space network protocols.

---

## 3.1 Architecture Overview

```
+------------------------------------------------------------------+
|                        APPLICATION LAYER                          |
|  [Anonymous Messaging] [Secure File Transfer] [Voice/Video]       |
+------------------------------------------------------------------+
                               |
+------------------------------------------------------------------+
|                     SPACETOR CIRCUIT LAYER                        |
|  +------------------+  +------------------+  +------------------+  |
|  | Circuit Manager  |  | Path Selector    |  | Key Manager      |  |
|  | (3D Routing)     |  | (TAPS/LWS)       |  | (QKD+PQC)        |  |
|  +------------------+  +------------------+  +------------------+  |
+------------------------------------------------------------------+
                               |
+------------------------------------------------------------------+
|                  SPIRALVERSE-AETHERMOORE CRYPTO                   |
|  +------------------+  +------------------+  +------------------+  |
|  | SCBE Engine      |  | AetherMoore      |  | LWS Core         |  |
|  | (Encryption)     |  | (13-Layer Geo)   |  | (Trust Weights)  |  |
|  +------------------+  +------------------+  +------------------+  |
+------------------------------------------------------------------+
                               |
+------------------------------------------------------------------+
|                      TRANSPORT LAYER                              |
|  +------------------+  +------------------+  +------------------+  |
|  | DTN Bundle       |  | LTP Protocol     |  | Contact Graph    |  |
|  | Protocol         |  | (Space Links)    |  | Scheduler        |  |
|  +------------------+  +------------------+  +------------------+  |
+------------------------------------------------------------------+
                               |
+------------------------------------------------------------------+
|                      PHYSICAL LAYER                               |
|  [RF Links] [Optical/Laser Links] [QKD Channels]                  |
+------------------------------------------------------------------+
```

---

## 3.2 Core Components (from Spiralverse-AetherMoore)

### 3.2.1 SCBE Engine (`src/scbe_engine.py`)

The **Spiral Chaos-Based Encryption Engine** provides the core cryptographic operations:

**Configuration:**
```python
@dataclass
class SCBEConfig:
    chaos_iterations: int = 1000    # Logistic map iterations
    key_size: int = 256             # Key bits
    block_size: int = 16            # Block size bytes
    harmonic_d: float = 2.0         # Dimensional depth
    harmonic_R: int = 1000          # Harmonic range
```

**5-Axis Chaos Generator:**
```python
class ChaosGenerator:
    """5-axis chaos generation using logistic map"""
    
    def _init_state(self, seed: bytes) -> np.ndarray:
        h = hashlib.sha3_512(seed).digest()
        state = np.zeros(5)
        for i in range(5):
            state[i] = int.from_bytes(h[i*8:(i+1)*8], 'big') / (2**64)
            state[i] = 0.1 + 0.8 * state[i]  # Map to (0.1, 0.9)
        return state
    
    def iterate(self, r: float = 3.99) -> np.ndarray:
        self._state = r * self._state * (1 - self._state)
        return self._state.copy()
```

**Key Derivation:**
- PBKDF2-HMAC with SHA3-256
- 100,000 iterations minimum
- Chaos enhancement via 1000 logistic map iterations
- Final key: SHA3-256(initial || chaos_stream)

### 3.2.2 AetherMoore Geometry (`src/aethermoore_geometry.py`)

The **13-Layer Hyperbolic Security Stack** provides defense-in-depth:

**Mathematical Foundation:**
- Poincare Disk Model: D = {z in C : |z| < 1}
- Hyperbolic Distance: d(z1, z2) = 2 * arctanh(|z1 - z2| / |1 - conj(z1)*z2|)
- Mobius Transformations for layer rotations

**Layer Curvatures (Golden Ratio Based):**
```python
PHI = (1 + math.sqrt(5)) / 2  # Golden ratio
LAYER_CURVATURES = [-1 / (PHI ** i) for i in range(13)]
# Results in: [-1.0, -0.618, -0.382, -0.236, ...]
```

**Security Trajectory:**
```python
def traverse_layers(self, point: HyperbolicPoint) -> List[HyperbolicPoint]:
    """Transform point through all 13 security layers"""
    current = point.z
    trajectory = [HyperbolicPoint(current)]
    
    for i, transform in enumerate(self.layer_transforms):
        curvature = self.LAYER_CURVATURES[i]
        scaled = current * (1 + curvature * 0.1)
        current = transform.apply(scaled)
        trajectory.append(HyperbolicPoint(current))
    
    return trajectory  # 14 points: origin + 13 layers
```

### 3.2.3 LWS Core (`src/lws_core.py`)

The **Langues Weighting System** implements Six Sacred Tongues encoding:

**Core Formula:**
```
W(x) = sum_{i=1}^{n} alpha_i * phi(x_i) * delta(c_i)

Where:
- alpha_i: Base weight (Hebrew gematria-derived)
- phi(x_i): Phonetic transformation function
- delta(c_i): Contextual modifier based on position
```

**Hebrew Gematria Mapping:**
```python
class HebrewLetter(Enum):
    ALEPH = 1
    BET = 2
    GIMEL = 3
    # ... through
    TAV = 400
```

**Phonetic Feature Vectors:**
```python
@dataclass
class PhoneticVector:
    voicing: float    # 0 = unvoiced, 1 = voiced
    place: float      # 0-1 articulation place
    manner: float     # 0-1 articulation manner
    nasality: float   # 0 = oral, 1 = nasal
```

### 3.2.4 Spiralverse Integration (`src/spiralverse_integration.py`)

The **SpiralverseSystem** class unifies all components:

```python
class SpiralverseSystem:
    VERSION = '1.0.0'
    PROTOCOL_ID = 'SPIRALVERSE-AETHERMOORE-QR'
    
    def __init__(self, master_key: bytes):
        self.scbe = SCBEEngine()
        self.derived_key = self.scbe.derive_key(master_key)
        self.hyperbolic = HyperbolicSpace(self.derived_key)
        self.geometry = SpiralverseGeometry(self.hyperbolic)
        self.lws = LWSEngine()
        self.lws_binding = LWSCryptoBinding(self.lws)
```

**Authorization Token Structure:**
```python
@dataclass
class AuthorizationToken:
    token_id: str                    # SPIRALVERSE-AETHERMOORE-QR-XXXX
    subject: str                     # User/relay identifier
    timestamp: float                 # Unix timestamp
    geometric_signature: bytes       # 13-layer trajectory hash
    semantic_binding: bytes          # LWS-derived binding
    encrypted_payload: bytes         # SCBE-encrypted data
```

---

## 3.3 SpaceTor Protocol Components

### 3.3.1 Circuit Manager

Responsible for:
- 3D circuit construction considering orbital positions
- Light-lag budget calculation
- DTN contact window scheduling
- Multi-path circuit creation (combat mode)

### 3.3.2 Path Selector

Integrates TAPS algorithms with LWS trust vectors:

```python
def select_path(self, source, destination, trust_policy):
    candidates = self.get_available_relays()
    
    for relay in candidates:
        # Compute 6D trust vector
        trust_vector = self.lws.compute_trust_vector(relay)
        
        # Apply TAPS scoring
        taps_score = self.taps.score_relay(
            relay, 
            trust_policy,
            trust_vector
        )
        
        # Factor in 3D latency
        latency = self.compute_3d_latency(source, relay, destination)
        
        relay.combined_score = taps_score / (1 + latency/1000)
    
    return self.select_circuit(candidates, min_hops=3)
```

### 3.3.3 Key Manager

Handles hybrid QKD+PQC key establishment:

| Scenario | Key Source | Encryption |
|----------|------------|------------|
| QKD available | QKD + Kyber hybrid | Optimal security |
| QKD unavailable | Kyber-1024 only | PQC fallback |
| Combat mode | Pre-shared + Kyber | Minimal handshake |

---

## 3.4 Network Topology Model

### 3.4.1 Node Types

| Type | Location | Latency to Earth | Role |
|------|----------|------------------|------|
| Ground | Earth surface | 0 | Entry/Exit |
| LEO | 400-2000 km | 2-15 ms | Transit |
| GEO | 35,786 km | 120 ms | Transit |
| L1/L2 | Lagrange points | 1.3s (lunar) | Relay |
| Lunar | Moon surface | 1.3s | Relay/Exit |
| Deep Space | >1 AU | Minutes-hours | Relay |

### 3.4.2 Link Types

- **RF Links**: Ka/Ku-band, bent-pipe or ISL
- **Optical Links**: Laser communication, enables QKD
- **Store-Forward**: DTN bundle relay for intermittent links

---

## 3.5 Data Flow Example

**Scenario:** User on Earth sends anonymous message to Lunar base

1. **Application** creates message payload
2. **Circuit Manager** constructs 3-hop circuit:
   - Entry: Ground relay (US)
   - Middle: L1 relay station
   - Exit: Lunar surface relay
3. **Key Manager** establishes session keys:
   - Entry: QKD (optical ground link)
   - Middle: Kyber-1024 (RF uplink)
   - Exit: Kyber-1024 (RF)
4. **SCBE Engine** performs onion encryption
5. **AetherMoore** validates geometric trajectory
6. **DTN Bundle** wraps encrypted payload
7. **Transport** delivers via scheduled contacts
8. **Total latency**: ~3-5 seconds (dominated by light-lag)

---

**Previous:** [[Related-Work]] | **Next:** [[Swarm-Network-Protocol]] | **Home:** [[Home]]