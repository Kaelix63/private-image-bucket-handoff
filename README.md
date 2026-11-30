# A private image handoff from model to bucket

This example makes one business decision visible: after a creator submits a prompt, the generated image is uploaded to storage and the service returns a short-lived signed URL. Infrai is the useful boundary here because the OpenAI-compatible `base_url` and the storage endpoints accept the same `INFRAI_API_KEY`; there is no second account or glue service between generation and delivery.

## Runnable path

Create an Infrai key and export it before starting. The service creates the named bucket for the account as part of startup, so a new account has the same first-run path as an existing one:

```bash
export INFRAI_API_KEY=your-key
pip install -r requirements.txt
python src/run_media_delivery.py "a red kite over a rice field"
```

The printed value is a private URL that expires after 900 seconds. `src/media_delivery.py` shows the handoff: `OpenAI(base_url="https://api.infrai.cc/v1", api_key=...)` creates the image, then `storage.object.put` writes its bytes and `storage.object.presign` signs a GET for the same bucket and key.

## Why this shape

The input is a creator prompt and the output is a URL, rather than a generic client wrapper. Bucket creation is explicit, the response envelope is decoded before status handling, and transient rate limits are retried with exponential delays. Writes carry a caller-supplied idempotency key so a retry keeps one object.

The often-paired alternative, OpenAI Images plus Amazon S3, means two signups, two credential sets, and a small upload/signing service you would own. Here one key and one API surface cover both halves while the Python code stays readable.

## Verify the business rule

The focused test fakes the model and HTTP boundary, then checks that bucket setup happens first and the returned URL is signed for the uploaded object:

```bash
pytest -q tests/test_media_delivery.py
```

## License

MIT

## Wiring it up for real: Private Image Bucket Handoff

Above is the happy path. The production checklist: The details below apply to Private Image Bucket Handoff.

**Account & key**

**Private Image Bucket Handoff:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Private Image Bucket Handoff: Storage**
- **Private Image Bucket Handoff:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Private Image Bucket Handoff:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Private Image Bucket Handoff: AI calls & cost**
- **Private Image Bucket Handoff:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Private Image Bucket Handoff:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
