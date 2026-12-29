# tenzro-cookbook

The official Tenzro cookbook: short, verified recipes for building with [Tenzro](https://www.tenzro.com) — the SDKs, MCP and wallets. Each recipe says exactly what was verified and links to its source.

| Recipe | Language | What it does |
| --- | --- | --- |
| [TypeScript: chain id and balance](recipes/typescript-chain-id-and-balance.md) | TypeScript | Read-only client with `tenzro-sdk` |
| [Rust: chain id and balance](recipes/rust-chain-id-and-balance.md) | Rust | Read-only client with `tenzro-sdk` |
| [Python: chain id and balance](recipes/python-chain-id-and-balance.md) | Python | Install from the repository |
| [Go: chain id and balance](recipes/go-chain-id-and-balance.md) | Go | Read-only client with `tenzro-sdk-go` |
| [MCP: check the server](recipes/mcp-check-the-server.md) | curl | `server/discover` against the MCP server |
| [MCP: client config](recipes/mcp-client-config.md) | JSON | Register the server in an MCP client |
| [OpenAI-compatible clients](recipes/openai-compatible.md) | Python | `base_url` against the network; model list open, calls paid or signed in |
| [Passkey wallet](recipes/passkey-wallet.md) | link | Pointer to the live tutorial |
| [Creating a did:tenzro identity](recipes/did-tenzro-create.md) | walkthrough | The registration flow and RPC methods; the call that runs without a key is verified |

More walkthroughs live in the [tutorials](https://www.tenzro.com/tutorials): governance voting, x402 payments, running a light node, a validator or a provider, and serving a model.

Verification notes: the recipes were rechecked against the live network on 29 Dec 2026 (`https://rpc.tenzro.com`, `https://mcp.tenzro.com/mcp`); each recipe's "What was verified" section says exactly what was run, when, and what it printed.

Contributing: see [CONTRIBUTING.md](CONTRIBUTING.md). Security: see [SECURITY.md](SECURITY.md). License: Apache 2.0.
