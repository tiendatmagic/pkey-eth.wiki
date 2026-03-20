Security and Privacy

Security is the core foundation of PKey ETH. Unlike other tools that might send your keys to a server, PKey ETH operates entirely on your hardware.

- **Zero-Backend Architecture**: Not a single network request is made during the generation process. All math happens in RAM.
- **No Storage**: Private keys are never saved to cookies, local storage, or databases. Once you refresh the page, the data is gone.
- **Offline Capable**: You can run this repository on an "Air-Gapped" computer with no internet connection for maximum security.
- **Secure Entropy**: We use the `crypto.getRandomValues()` API (CSPRNG) to ensure private keys are truly unique and impossible to guess.