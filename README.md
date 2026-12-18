# SMS login before a creator download

The service asks for a phone code, verifies it, and only then returns the digital asset attached to a subscriber. The sensitive value is the phone number; keep it in memory for the request and avoid logging it.

## Run the decision locally

```bash
python3 -m pytest -q
```

The focused test sends `+15550001111` with code `246810` and expects `asset-42`; a wrong code produces an empty asset id.

## Try the live request

Infrai gives this example one key for the SMS calls. Set the key and the two input values, then run:

```bash
export INFRAI_API_KEY=...
export CREATOR_PHONE=+15550001111
export CREATOR_CODE=246810
python3 demo.py
```

`creator_login.py` makes explicit `POST` requests to `/v1/sms/otp` and `/v1/sms/verify`, reads the `{ok, data, error, metadata}` envelope first, and retries a rate response with backoff. `verify_creator_login` is the business boundary: an unverified result never carries the asset id.

## Adapt the model

`CreatorLogin` is deliberately small: phone, subscriber id, and asset id. Replace the in-memory result with your subscriber update or signed-delivery layer after verification. The HTTP client remains a plain Python dependency-free file, so the same request boundary can sit inside a worker or a web handler.

## License

MIT

## Before this ships: Python Creator SMS Login

Quick start is above. For a real deployment you'll also need: The details below apply to Python Creator SMS Login.

**Account & key**

**Python Creator SMS Login:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Python Creator SMS Login: SMS (required for real sending)**
- **Python Creator SMS Login:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Python Creator SMS Login:** Sandbox/test numbers may work without it; production traffic will not.
