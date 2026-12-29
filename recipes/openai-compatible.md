# Point an OpenAI-compatible client at a Tenzro node

A Tenzro node serves `GET /v1/models`, `POST /v1/chat/completions`, `POST /v1/responses` and `POST /v1/embeddings` in the OpenAI wire format, so a client that lets you set `base_url` reaches it.

```python
from openai import OpenAI

# The node has no API keys. The OpenAI client insists on a value, so pass a placeholder.
client = OpenAI(base_url="https://rpc.tenzro.com/v1", api_key="unused")
print([m.model_id for m in client.models.list().data])   # models served right now
r = client.chat.completions.create(
    model="<a model id from the list>",
    messages=[{"role": "user", "content": "hi"}],
    # Tenzro fields ride in the body; a priced call carries the payer's signed payment.
    extra_body={"payment": {"payer": "0x...", "payment_id": "0x...", "authorization": "0x..."}},
)
# Embeddings: the node serves float encoding only, so say so explicitly.
e = client.embeddings.create(model="<embedding model id>", input="hi", encoding_format="float")
```

Listing models needs no credentials. A call is admitted by the node's access policy and paid one of two ways:

- **Payment in the body.** `payment` is a `PayerSettle` the payer signed for the call (`{payer, payment_id, authorization}`); `channel_voucher` pays through a funded payment channel instead. Build either with a Tenzro SDK; the response's `settlement` field reports what was charged.
- **An access token.** A caller who signed in with a passkey or hardware key holds a DPoP-bound token and sends `Authorization: DPoP <token>` with a fresh `DPoP` proof on every request. The stock OpenAI client does not make DPoP proofs, so use a Tenzro SDK for this path.

A model this node only forwards to another provider is never free: with no credential and no payment the call is refused with HTTP 402. A model the node does not serve at all answers HTTP 404 with code `model_not_served`.

## What was verified

Run on 29 Dec 2026 with `curl` against `https://rpc.tenzro.com/v1`: `GET /v1/models` answered without credentials (an empty list that day, with the node's `data_policy`), and `POST /v1/chat/completions` and `/v1/embeddings` for a model the node does not serve answered HTTP 404 `model_not_served`. The OpenAI Python client and a completed chat call were not run: a completed call needs a served model and a payment or token.

Source: [docs/chat-api.md](https://github.com/tenzro/tenzro-network/blob/main/docs/chat-api.md), "OpenAI-compatible HTTP surface", and [docs/ACCESS.md](https://github.com/tenzro/tenzro-network/blob/main/docs/ACCESS.md).
