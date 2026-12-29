# Passkey wallet (pointer)

On Tenzro Network a person's wallet is a passkey account. The account's signing key is an ML-DSA-65 key that the browser derives from the passkey (WebAuthn PRF) when it is needed; the DID derives from that key. A WebAuthn assertion on its own approves nothing. The account's keystore, held in consensus state, links the passkeys allowed to act for it, so a second device is linked by a passkey already on the account, and there is no seed phrase to write down.

This recipe contains no code on purpose: the working walkthrough lives in the live tutorial and we do not copy code here that we have not run ourselves.

Source: [Build a passkey wallet](https://www.tenzro.com/tutorials/build-a-passkey-wallet); the account model is in [TDIP.md](https://github.com/tenzro/tenzro-network/blob/main/docs/TDIP.md), section 3.1.1.
