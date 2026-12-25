# OpenClaw Worker

Docker Compose base for an OpenClaw worker deployment. This repository provides a rock-solid runtime base only. Instance-specific configuration is layered on top in a private repository with a local `compose.override.yaml` (auto-merged by Docker Compose) and `config/openclaw/` payload.

## Services

- `openclaw-init` — prepares the OpenClaw state directory, cache volumes and writes the Docker bridge gateway IP as `PROXY_IP` for trusted-proxy setups.
- `openclaw` — OpenClaw runtime (`ghcr.io/disafronov/openclaw-runtime`).

No Insister, bootstrap projection, or agent/persona files are included in the base. Add them in the instance overlay when needed.

## Setup

Use Docker Compose 2.24.0 or later. All dotenv files are optional.

1. Set required Compose interpolation values through the deployment environment or project `.env`:

   ```sh
   cp .env.example .env
   ```

   Replace `OPENCLAW_GATEWAY_TOKEN` before deployment.
2. Keep instance-specific runtime variables in `.openclaw.env` (not passed to Compose interpolation). The base loads it into the `openclaw` service when present.

## Run

```sh
docker compose up -d
```

Check the effective merged configuration before deploying an instance overlay:

```sh
docker compose config
```

## Ports

- Gateway: `${OPENCLAW_BIND_ADDRESS:-127.0.0.1}:${OPENCLAW_GATEWAY_PORT:-3072}` -> container `3072`
- MCP apps sandbox: `${OPENCLAW_MCP_APPS_BIND_ADDRESS:-127.0.0.1}:${OPENCLAW_MCP_APPS_PORT:-3073}` -> container `3073`

Bind addresses and ports are configured via `.env` (Compose interpolation only).

## Volumes

- `openclaw-state` — OpenClaw state and workspace (`/home/node/.openclaw`)
- `openclaw-update-captures` — update captures
- `openclaw-auth-secrets` — OpenClaw auth secrets
- `openclaw-trash` — trash
- `openclaw-cache` — persistent cache (`/home/node/.cache`, including npm/uv caches)
- `openclaw-local` — local user data (`/home/node/.local`)

## Instance overlay

Place `compose.override.yaml` next to `compose.yaml` in the instance repository. Docker Compose merges `compose.yaml` and `compose.override.yaml` automatically.

Typical overlay responsibilities:

- add `insister` and make `openclaw` depend on it;
- mount `config/openclaw/bootstrap.json5` and `config/openclaw/insister.yaml`;
- mount immutable agent/persona files from `config/openclaw/agents/...`;
- add instance-specific env, domains, secrets and service settings.

Example layout:

```text
.
├── compose.yaml              # this base
├── compose.override.yaml     # instance-specific additions
├── .env
├── .openclaw.env
└── config/
    └── openclaw/
        ├── bootstrap.json5
        ├── insister.yaml
        └── agents/
            └── entries/
                └── <agent>/
                    ├── AGENTS.md
                    ├── IDENTITY.md
                    ├── SOUL.md
                    ├── TOOLS.md
                    ├── USER.md
                    └── avatar.jpg
```

`config/openclaw/` is instance payload/base input. The live OpenClaw config is stored in the state volume and may be reconciled by Insister when the overlay adds it.
