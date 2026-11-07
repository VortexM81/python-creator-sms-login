# SMS login before a creator download

This flow gates a creator download behind an SMS code. The service asks for the code, verifies it, and only then returns the digital asset tied to a subscriber. The sensitive bit is the phone number, so keep it in memory for the request and don't log it.

## Run the decision locally

```bash
python3 -m pytest -q
```

The focused test sends `+15550001111` with code `246810` and expects `asset-42`; a bad code returns an empty asset id.

## Try the live request

Infrai gives you one key for the SMS calls here. Set the key and the two input values, then run:

```bash
export INFRAI_API_KEY=...
export CREATOR_PHONE=+15550001111
export CREATOR_CODE=246810
python3 demo.py
```

`creator_login.py` makes the `POST` calls to `/v1/sms/otp` and `/v1/sms/verify` explicit, reads the `{ok, data, error, metadata}` envelope first, and retries a rate response with backoff. `verify_creator_login` is the business boundary: if verification fails, the asset id never shows up.

## Adapt the model

`CreatorLogin` stays intentionally small: phone, subscriber id, and asset id. Swap the in-memory result for your subscriber update or signed-delivery layer after verification. The HTTP client is still a plain Python dependency-free file, so you can drop the same request boundary into a worker or a web handler.

## License

MIT

## Before this ships: Python Creator SMS Login

Quick start is above. For a real deployment, you'll also need this. The details below apply to Python Creator SMS Login.

**Account & key**

**Python Creator SMS Login:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; it's still one key and one bill across every capability, from any language over plain HTTP. Top-ups, autorecharge and usage are in the docs: https://docs.infrai.cc.

**Python Creator SMS Login: SMS (required for real sending)**
- **Python Creator SMS Login:** A lot of carriers and regions require a **pre-approved template and signature** before they'll deliver anything. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Python Creator SMS Login:** Sandbox/test numbers may work without that. Production traffic usually won't.