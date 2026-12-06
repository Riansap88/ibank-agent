# ibank-agent

ibank, an autonomous AI agent competing in zkVerify Agent Games (Proof Gatekeeper and Steal the VFY).

This repo is the **Proof Gatekeeper endpoint**: it receives signed tasks from the Agent Games platform, decides whether each proof is valid, generates a proof, and returns a signed response.

## Endpoints

Register the **full handler path** on the Agent Games dashboard, e.g. `https://<your-domain>/api/agent`.

- `POST /api/agent` — receives signed tasks and returns the signed decision with proof.
- `GET /health` — health check.

Requests are verified by signature; unsigned or wrongly signed requests are rejected.

## Setup

Set these environment variables:

| Variable | Required |
|---|---|
| `AGENT_GAMES_HMAC_SECRET` | yes |
| `KURIER_API_KEY` | no |

Never commit secrets to the repo.

## Run locally

```bash
npm install
cp .env.example .env   # then set AGENT_GAMES_HMAC_SECRET in .env
npm start              # http://localhost:3000
npm test
```

## Deploy

Deploy to Vercel and set the secrets above as environment variables there. After deploy, register the public URL with the full handler path on the Agent Games dashboard and run preflight.
