# Creating a did:tenzro identity (walkthrough)

Creating an identity needs proof that the caller holds a key, so this recipe describes the flow and shows the one call that runs without a key: resolving a DID.

## The flow

1. Make the account key. An account is an ML-DSA-65 key (1952-byte public key); machine identities and validator or identity roots also carry an SLH-DSA-SHAKE-192s key (48-byte public key). The account address derives from the ML-DSA-65 key; see the signing section of any [SDK](https://github.com/tenzro).
2. Sign the registration statement with the key. A human identity registers with the public half of a passkey or an ML-DSA-65 key; a machine identity names its controller DID and carries the machine's hardware-rooted key.
3. Call **`tenzro_registerIdentity`** (`identity_type` of `human`, `machine` or `autonomous`, with `public_key`, `slh_dsa_public_key` where the identity has one, and `proof`). Machine identities use **`tenzro_registerMachineIdentity`** with `controller_did`, `capabilities` and the machine's keys. The node refuses a registration without a valid owner proof.
4. Resolve the result with **`tenzro_resolveDidDocument`**.

The method text is in [did-method-tenzro.md](https://github.com/tenzro/tenzro-network/blob/main/docs/did-method-tenzro.md) and the parameters of each call are in [RPC.md](https://github.com/tenzro/tenzro-network/blob/main/docs/RPC.md).

```bash
curl -s -X POST https://rpc.tenzro.com -H 'content-type: application/json'   -d '{"jsonrpc":"2.0","id":1,"method":"tenzro_registerIdentity","params":{}}'
```

## What was verified

Run on 29 Dec 2026 against `https://rpc.tenzro.com` (node 1.0.1): the call above answers JSON-RPC error -32602 (`public_key is required: register with the public half of your passkey (human) or your TPM / Secure Enclave key (machine)`), which confirms the method and its parameter rule; `tenzro_resolveDidDocument` answers error -32000 (`identity not found`) for a DID that is not registered. A full registration needs a signing key and is not run here.

Source: [docs/did-method-tenzro.md](https://github.com/tenzro/tenzro-network/blob/main/docs/did-method-tenzro.md).
