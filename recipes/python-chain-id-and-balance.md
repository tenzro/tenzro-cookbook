# Python: read the chain id and a balance

Install the Python SDK from its repository and read from the Tenzro network.

```bash
pip install git+https://github.com/tenzro/tenzro-sdk-python
```

```python
from tenzro import NetworkRpcClient, RpcClient

with NetworkRpcClient.connect() as node:       # finds the staked RPC operators on chain
    print(node.get_finalized_block(), node.get_balance(["0x" + "00" * 32]))

with RpcClient("https://rpc.tenzro.xyz") as node:   # or one endpoint
    print(int(node.eth_chain_id(), 16), node.get_balance(["0x" + "00" * 32]))
```

Replace the zero address with a real 32-byte address. `NetworkRpcClient` takes the staked operators from the chain; `RpcClient` takes one endpoint. Python 3.10 or newer.

## What was verified

Installed from the repository into a clean virtual environment and run on 7 Dec 2026 against the live network: the first block printed `0x22a 0x0`, the second `13380 0x0`.

Source: [tenzro-sdk-python README](https://github.com/tenzro/tenzro-sdk-python#readme).
