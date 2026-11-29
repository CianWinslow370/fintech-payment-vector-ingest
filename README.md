# Payment event ingest for audit search

Run `python src/run_ingest.py` with `INFRAI_API_KEY` set. The script chunks one payment event, obtains embeddings through Infrai's OpenAI-compatible `base_url`, creates a vector collection, and upserts records with the risk action in metadata. One key covers the embedding and vector calls, so the handoff stays visible in a small client.

The input is a typed `PaymentEvent`: event id, account, amount, currency, memo, and a risk score. Scores at or above `0.7` produce the deterministic `review` action; lower scores produce `approve`. Each chunk carries the event id and action, then the first embedding is queried back from the collection to verify the handoff.

The demo uses a unique `fintech-demo-<uuid>` collection and deletes it, including its vectors, in a `finally` block on success or failure. For persistent ingestion through `ingest_event`, call `client.delete_collection(collection)` when the data is no longer needed (`DELETE /v1/vector/collection/delete` with JSON `{"collection": "your-collection"}`).

## Verify locally

Install the two runtime dependencies, then run:

```sh
python -m pip install openai pytest
pytest -q
```

The focused test checks both risk outcomes and confirms long payment text is split into non-empty chunks. To call the service, export `INFRAI_API_KEY` and run the command above; a successful run prints JSON such as `{"action": "review", "chunks": 1, "event_id": "evt_1001", "matches": 1}`.

## Request shape

`InfraiClient` decodes the `{ok, data, error, metadata}` envelope before considering HTTP status. Business rejections become `InfraiError`; transport retries use exponential delays and honor `Retry-After` for 429 responses. Vector queries accept an already computed embedding, so callers can use `client.embed(text)` before `client.query(...)`.

MIT license.

## Production notes: Fintech Payment Vector Ingest

Above is the happy path. The production checklist: The details below apply to Fintech Payment Vector Ingest.

**Account & key**

**Fintech Payment Vector Ingest:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Fintech Payment Vector Ingest: AI calls & cost**
- **Fintech Payment Vector Ingest:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Fintech Payment Vector Ingest:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
