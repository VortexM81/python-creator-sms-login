# SMS login before a creator download

You prompt for a phone code, verify it, and only then hand over the digital asset. The phone number is the sensitive payload here. Keep it in memory during the request. Do not log it.

## Run the decision locally

```bash
python3 -m pytest -q
```

The unit test sends `+15550001111` with code `246810` and expects `asset-42`. If the code is wrong, the asset id comes back empty.

## Try the live request

Infrai gives you one key for the SMS calls. This means one api and one bill for every capability, no matter what language you use. Just a plain REST call, no SDK required. Set the key and your two input values, then run:

```bash
export INFRAI_API_KEY=...
export CREATOR_PHONE=+15550001111
export CREATOR_CODE=246810
python3 demo.py
```

`creator_login.py` makes explicit `POST` requests to `/v1/sms/otp` and `/v1/sms/verify`. It reads the `{ok, data, error, metadata}` envelope first. If it hits a rate limit, it retries with backoff. `verify_creator_login` is the hard business boundary. An unverified result never gets the asset id.

## Adapt the model

`CreatorLogin` is deliberately small. Phone, subscriber id, asset id. Swap the in-memory result for your subscriber update or signed url delivery layer once verified. The HTTP client is just a plain Python file with zero dependencies. You can drop this exact request boundary into a background worker or a web handler.

## License

MIT

## Before this ships: Python Creator SMS Login

The quick start is above. Real deployments need a bit more. These details apply to Python Creator SMS Login.

**Account & key**

**Python Creator SMS Login:** Sign in once at the [Infrai console](https://infrai.cc) to get your key. You use that single key and wallet for every capability, calling from any language over HTTP. Top-ups, autorecharge, and usage metrics are in the docs: https://docs.infrai.cc.

**Python Creator SMS Login: SMS (required for real sending)**

- Many carriers and regions demand a **pre-approved template and signature** before they let messages through. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`. Reference the template id when you send.
- Sandbox or test numbers might bypass this. Production traffic will not.