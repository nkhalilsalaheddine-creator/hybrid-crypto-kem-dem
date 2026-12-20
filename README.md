# Hybrid Cryptography Lab

An educational project exploring hybrid cryptosystems, combining asymmetric cryptography and symmetric encryption through a KEM/DEM-inspired architecture.

The project demonstrates two classical hybrid encryption approaches:

- **X25519 + HKDF-SHA256 + AES-256-GCM**
- **RSA-3072 + RSA-OAEP-SHA256 + AES-256-GCM**

It includes a Python cryptographic implementation, automated tests, performance benchmarks, and a local web interface built with FastAPI and React.

> **Project status:** Classical cryptographic implementations and the educational web interface are available. Post-quantum cryptography is planned but has **not yet been implemented**.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Cryptographic Design](#cryptographic-design)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Using the Web Interface](#using-the-web-interface)
- [Running Tests](#running-tests)
- [Running Benchmarks](#running-benchmarks)
- [Post-Quantum Cryptography Status](#post-quantum-cryptography-status)
- [Security Considerations](#security-considerations)
- [Technologies](#technologies)

---

## Features

### Cryptographic Implementations

- X25519 ephemeral key agreement.
- HKDF-SHA256 key derivation.
- AES-256-GCM authenticated encryption.
- RSA-3072 key generation.
- RSA-OAEP-SHA256 encryption of symmetric keys.
- Hybrid encryption combining asymmetric and symmetric cryptography.
- Additional Authenticated Data (AAD) support.
- Tampering detection through AES-GCM authentication.

### Web Interface

- Local educational interface built with React.
- FastAPI backend connected to the original Python cryptographic modules.
- Interactive encryption and decryption demonstrations.
- X25519 and RSA algorithm selection.
- Base64-encoded encrypted packet handling.
- AAD input support.
- Tampering demonstration.
- Performance comparison and benchmark visualizations.
- API documentation through FastAPI.

### Testing and Benchmarking

- Automated unit and API tests using pytest.
- Cryptographic correctness validation.
- Invalid-key and tampering tests.
- Encryption and decryption performance measurements.
- Comparison between hybrid X25519 and RSA approaches.
- Recorded benchmark results and generated plots.

---

## Architecture

The project follows a layered architecture:

```text
React Frontend
      |
      | HTTP / JSON
      v
FastAPI Backend
      |
      v
Python Cryptographic Modules
      |
      +-- X25519 Key Agreement
      |
      +-- HKDF-SHA256
      |
      +-- AES-256-GCM
      |
      +-- RSA-3072 / RSA-OAEP
```

The frontend handles user interaction and visualization. The backend exposes the cryptographic operations through an API, while the original Python modules remain responsible for the cryptographic implementation.

---

## Cryptographic Design

### 1. X25519 Hybrid Encryption

The X25519 implementation uses ephemeral key agreement to establish a shared secret.

The shared secret is then processed through HKDF-SHA256 to derive an AES-256 key.

The resulting key encrypts the message using AES-256-GCM.

**Workflow:**

1. Generate an ephemeral X25519 key pair.
2. Perform X25519 key agreement.
3. Derive an encryption key using HKDF-SHA256.
4. Encrypt the plaintext using AES-256-GCM.
5. Produce an encrypted packet containing the information required for decryption.

**Cryptographic primitives:**

| Component | Algorithm |
|---|---|
| Key agreement | X25519 |
| Key derivation | HKDF-SHA256 |
| Symmetric encryption | AES-256-GCM |

**Note:** X25519 is a Diffie-Hellman key agreement mechanism, not technically a Key Encapsulation Mechanism (KEM).

### 2. RSA Hybrid Encryption

The RSA implementation uses asymmetric cryptography to protect a randomly generated symmetric key.

Instead of encrypting the entire message with RSA, the system encrypts the AES key using RSA-OAEP.

The message itself is encrypted using AES-256-GCM.

**Workflow:**

1. Generate an RSA-3072 key pair.
2. Generate a random AES-256 key.
3. Encrypt the AES key using RSA-OAEP-SHA256.
4. Encrypt the plaintext using AES-256-GCM.
5. Combine the encrypted key and ciphertext into an encrypted packet.

**Cryptographic primitives:**

| Component | Algorithm |
|---|---|
| Asymmetric encryption | RSA-3072 |
| Padding | RSA-OAEP-SHA256 |
| Symmetric encryption | AES-256-GCM |

### 3. Comparison

Both implementations demonstrate the hybrid encryption principle: asymmetric cryptography protects or establishes the symmetric key, while symmetric cryptography handles the actual message encryption.

They differ in their key-establishment mechanisms and security properties.

---

## Project Structure

```text
hybrid_crypto_kem_dem/
│
├── backend/
│   ├── __init__.py
│   └── main.py
│
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── src/
│       ├── main.jsx
│       ├── styles.css
│       └── effects.css
│
├── src/
│   └── hybrid_crypto/
│       ├── __init__.py
│       ├── kem_x25519.py
│       ├── kdf_hkdf.py
│       ├── dem_aesgcm.py
│       ├── hybrid_cipher.py
│       ├── rsa_baseline.py
│       └── pq_hybrid_stub.py
│
├── benchmarks/
│   ├── __init__.py
│   ├── bench_hybrid_vs_rsa.py
│   ├── bench_primitives.py
│   └── visualize_results.py
│
├── benchmark_results/
│   ├── benchmark_results.json
│   └── plots/
│       ├── decryption_time.png
│       ├── encryption_time.png
│       ├── key_generation.png
│       └── round_trip_time.png
│
├── examples/
│   └── demo_session.py
│
├── tests/
│   ├── test_dem_aesgcm.py
│   ├── test_hybrid_cipher.py
│   ├── test_kdf_hkdf.py
│   ├── test_kem_x25519.py
│   ├── test_rsa_baseline.py
│   └── test_web_api.py
│
├── .gitignore
├── pyproject.toml
├── requirements.txt
└── README.md
```

---

## Requirements

- Python 3.10 or newer.
- Node.js 20.19+ or 22+.
- npm.
- Git.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/nkhalilsalaheddine-creator/hybrid-crypto-kem-dem.git

cd hybrid-crypto-kem-dem
```

### 1. Set up the Python environment

Create a virtual environment:

**Linux / macOS:**

```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows CMD:**

```cmd
py -m venv .venv
.venv\Scripts\activate
```

Install the project dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 2. Install frontend dependencies

```bash
cd frontend
npm install
cd ..
```

---

## Running the Application

The application can be run in development mode using two terminals.

### Terminal 1 — Start the Backend

From the project root:

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

The FastAPI backend will be available at:

- API: http://127.0.0.1:8000
- Interactive API documentation: http://127.0.0.1:8000/docs

### Terminal 2 — Start the Frontend

```bash
cd frontend
npm run dev
```

Open the frontend:

http://127.0.0.1:5173

The Vite development server proxies API requests to the local FastAPI backend.

---

## Running the Application in Production-Build Mode

To build the frontend:

```bash
cd frontend
npm install
npm run build
```

Return to the project root:

```bash
cd ..
```

Start the backend without development reload:

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open:

http://127.0.0.1:8000

This serves the built frontend through the backend, as configured in the application.

---

## Using the Web Interface

The interface provides an interactive environment for exploring hybrid encryption.

The main demonstrations include:

1. **Algorithm selection:** Choose between X25519-based and RSA-based hybrid encryption.
2. **Encryption:** Enter a plaintext message and encrypt it.
3. **Encrypted packet:** Inspect and copy the resulting Base64-encoded packet.
4. **Decryption:** Decrypt a packet using the corresponding recipient session.
5. **AAD:** Experiment with Additional Authenticated Data.
6. **Tampering:** Modify encrypted data and observe authentication failure.
7. **Benchmarks:** Explore recorded performance comparisons and live session timings.

The backend maintains temporary recipient sessions in memory. These sessions have a limited lifetime of 30 minutes, with a maximum of 64 sessions.

The benchmark charts use previously recorded benchmark results, while session timing measurements are generated during the live demonstration.

---

## Running Tests

From the project root:

```bash
python -m pytest -v
```

For a concise test summary:

```bash
python -m pytest -q
```

The test suite covers:

- X25519 key agreement.
- HKDF-SHA256 key derivation.
- AES-256-GCM encryption and decryption.
- Hybrid encryption workflows.
- RSA baseline encryption and decryption.
- Authentication and tampering detection.
- API behavior and error handling.
- UTF-8 message handling.
- AAD validation.
- Session lifecycle behavior.

---

## Running Benchmarks

Run the benchmark scripts from the project root.

### Primitive benchmarks

```bash
python -m benchmarks.bench_primitives
```

### Hybrid versus RSA comparison

```bash
python -m benchmarks.bench_hybrid_vs_rsa
```

### Generate visualizations

```bash
python -m benchmarks.visualize_results
```

Benchmark results are stored in:

```text
benchmark_results/
```

Generated plots are stored in:

```text
benchmark_results/plots/
```

---

## Post-Quantum Cryptography Status

<ins>Post-quantum cryptography is not implemented yet.</ins>

The project intends to explore a hybrid post-quantum approach combining:

- X25519 for classical key agreement.
- ML-KEM-768 for post-quantum key encapsulation.
- HKDF-SHA256 for key derivation.
- AES-256-GCM for symmetric authenticated encryption.

The planned architecture aims to combine classical and post-quantum key establishment.

However, the ML-KEM integration has not been developed or integrated into the application. The existing `pq_hybrid_stub.py` is currently only a placeholder.

**Consequently, the current implementation does not provide post-quantum security or quantum resistance.** The X25519 and RSA implementations are classical cryptographic approaches.

---

## Security Considerations

This project is an educational demonstration and is not intended for production use.

Important limitations:

- The backend handles plaintext during encryption and decryption.
- Private keys are maintained in server memory during temporary sessions.
- The application does not implement user authentication or a complete authenticated messaging protocol.
- It does not provide production-grade transport security, rate limiting, or public-key identity verification.
- AES-GCM authentication protects ciphertext integrity but does not establish the sender's identity.
- Downloaded encrypted packets are not independently portable without the corresponding recipient private key or session context.
- AAD must be retained separately when needed for decryption.
- The current implementation does not include a complete replay-protection mechanism.

Do not expose the development server publicly or use it to encrypt real confidential information.

---

## Technologies

### Cryptography and Backend

- Python
- `cryptography`
- FastAPI
- Uvicorn
- HKDF-SHA256
- X25519
- RSA-OAEP
- AES-256-GCM

### Frontend

- React 19
- Vite
- JavaScript
- CSS

### Testing and Benchmarking

- pytest
- HTTPX
- Matplotlib

---

## License

This project was developed for educational and academic purposes as part of a study of hybrid cryptosystems, applied cryptography, and the transition toward post-quantum cryptography.
