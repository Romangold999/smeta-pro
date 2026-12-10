# RemontMaster — MAX bot service

This service is isolated from the RemontMaster Mini App, website and admin.
It handles the MAX `bot_started` webhook and sends a welcome message with the native
`open_app` button for the already-connected Mini App.

## Hosting

Run the persistent Node.js server from this directory on a host that remains online.
Node.js 20.19+ is required. The host must expose a public HTTPS URL and forward requests
to the Node process on `PORT` (default: 3000).

This repository does not depend on Netlify or any serverless-functions platform.

## Environment variables

- `MAX_BOT_TOKEN` — secret token from MAX for Business. Never commit or send it in chat.
- `MAX_BOT_USERNAME` — public username of this MAX bot, without the @ sign.
- `MAX_WEBHOOK_SECRET` — random secret, 5–256 characters.
- `MAX_WEBHOOK_URL` — public HTTPS URL ending in `/webhook`, used only by the registration script.
- `MAX_API_CA_PEM` — optional PEM certificate text for the Russian Trusted Root CA if the host's
  Node trust store does not trust MAX API's certificate chain.

## Start the server

Set the environment variables above, plus `PORT` if the host requires a specific internal port,
then run:

```sh
npm start
```

Health check: `GET /health`.

Register the webhook only after the public HTTPS endpoint is live and `GET /health` returns HTTP 200:

```sh
npm run register-webhook
```

The registration script checks existing MAX subscriptions first. If another webhook URL is
already registered, it stops without replacing it. Review the current subscription before making
any change. The script subscribes only to `bot_started`.

## MAX requirements

MAX sends `bot_started` to the registered webhook. The endpoint must use trusted HTTPS,
validate the `X-Max-Bot-Api-Secret` header and return HTTP 200 within 30 seconds.

MAX API calls use `https://platform-api2.max.ru` and the raw bot token in the
`Authorization` header. Keep TLS verification enabled; never disable certificate validation.

## Scope

- Handles `bot_started` only.
- Sends the welcome text and native `open_app` button.
- Does not store customer data.
- Does not change the Mini App, its URL, files, site or admin.
- Does not reply to arbitrary customer messages or collect contacts.
