# Point an OpenAI-compatible client at a Tenzro node

A Tenzro node serves `GET /v1/models`, `POST /v1/chat/completions` and `POST /v1/embeddings`, so a client that lets you set `base_url` works against it.

```python
from openai import OpenAI

client = OpenAI(base_url="https://rpc.tenzro.xyz/v1", api_key="<your key>")
print([m.model_id for m in client.models.list().data])   # models served right now
r = client.chat.completions.create(
    model="<a model id from the list>",
    messages=[{"role": "user", "content": "hi"}],
)
# Embeddings: the node serves float encoding only, so say so explicitly.
e = client.embeddings.create(model="<embedding model id>", input="hi", encoding_format="float")
```

Listing models needs no key. Chat and embeddings need credentials; a call without them is refused with HTTP 401. Pricing for each model is in the model list.

## What was verified

Run on 7 Dec 2026 with `openai` against `https://rpc.tenzro.xyz/v1`: `models.list()` returned the served model (`gemma4-e4b`, 131072 context, with its price card), and `POST /v1/chat/completions` and `/v1/embeddings` answered HTTP 401 without credentials. A completed chat call needs credentials and was not run.

Source: [docs/RPC.md](https://github.com/tenzro/tenzro-network/blob/main/docs/RPC.md).
