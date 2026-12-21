# `rattle-noise`

Sans-I/O **Noise Protocol Framework Revision 34** (`Noise_NN_25519_ChaChaPoly_SHA256`, `Noise_XX_25519_ChaChaPoly_SHA256`, and `Noise_IK_25519_ChaChaPoly_SHA256`) cryptographic handshake state machine and bidirectional AEAD transport session written in 100% pure Rattle.

## Features

- **Core Noise State Objects**: Specification-exact `CipherState` (including §4.2 `Rekey` at nonce `2^64 - 1`), `SymmetricState` (`InitializeSymmetric`, `MixKey`, `MixHash`, `MixKeyAndHash`, `EncryptAndHash`, `DecryptAndHash`, `Split`), and `HandshakeState`.
- **Standard Handshake Patterns**:
  - `Noise_NN_25519_ChaChaPoly_SHA256`: Unauthenticated ephemeral ECDH (`-> e`, `<- e, ee`).
  - `Noise_XX_25519_ChaChaPoly_SHA256`: Mutual static authentication with identity hiding (`-> e`, `<- e, ee, s, es`, `-> s, se`).
  - `Noise_IK_25519_ChaChaPoly_SHA256`: Single-RTT mutual authentication when responder static public key is known ahead of time (`<- s`, `-> e, es, s, ss`, `<- e, ee, se`).
- **Transport Session**: Automatic directional `Split` into `TransportSession` with channel-binding `handshake_hash`, remote static public key inspection, length-prefixed framing (`MAX_NOISE_MESSAGE_LEN = 65535`), and key rotation.

## License

Apache-2.0
