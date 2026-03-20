Technical Engine

PKey ETH is designed for maximum performance without sacrificing security.

- **Web Worker Parallelization**: Generating a vanity address is a "brute-force" task. We distribute the workload across multiple Web Workers.
- **Hardware Detection**: We use `navigator.hardwareConcurrency` to detect your CPU cores and match the thread count perfectly.
- **Cryptographic Stack**: We utilize low-level JavaScript implementations:
    - **noble-secp256k1**: For high-speed elliptic curve mathematics.
    - **js-sha3 (Keccak-256)**: To hash the public key for the final Ethereum address.
    - **ethers.js**: For standard BIP-39 mnemonic derivation and BIP-38/Web3 keystore encryption (scrypt).