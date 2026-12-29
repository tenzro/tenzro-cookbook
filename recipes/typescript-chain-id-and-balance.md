# TypeScript: read the chain id and a balance

Connect `tenzro-sdk` to the Tenzro network and read the chain id and an account balance.

```bash
npm install tenzro-sdk
```

```typescript
import pkg from "tenzro-sdk";
const { TenzroClient } = pkg;
const client = new TenzroClient({ endpoint: "https://rpc.tenzro.com", chainId: 13380 });
console.log(await client.getChainId(), await client.getBalance("0x" + "00".repeat(32)));
```

Replace the zero address with your own: an account address is `0x` plus 64 hex characters (the 20-byte account address padded with zeros). The network is chain id 13380 (`0x3444`); a local chain from `tenzro dev` is chain id 1337 at `http://127.0.0.1:8545`. To start from any node and let the client find the staked RPC operators, use `connectToNetwork({ seeds: ["https://rpc.tenzro.com"], chainId: 13380 })`.

## What was verified

Run on 29 Dec 2026 against `https://rpc.tenzro.com`: with `tenzro-sdk` 1.0.0 from npm, and with the 1.0.1 source built from the development tree, the snippet printed `13380 0n`. `connectToNetwork` is exported by both; it was not run here.

Source: [tenzro-sdk-typescript README](https://github.com/tenzro/tenzro-sdk-typescript#readme).
