# sensusai_chat_v2

OpenClaw outbound-only channel plugin for Sensus AI v2 worker.

- Plugin ID: `sensusai_chat_v2`
- Protocol Channel ID (default): `openclaw-connect-v2`
- Transport: WebSocket device-outbound connection

## Public Repository Safety

This repository is public.

Do **not** commit any real values for:
- device secret
- connect token
- admin key
- cloud secrets

Use placeholders only.

## Quick Start

1. Install plugin from local path:

```bash
openclaw plugins install -l /path/to/sensusai_chat_v2
```

2. Enable plugin:

```bash
openclaw plugins enable sensusai_chat_v2
```

3. Configure channel parameters in OpenClaw UI:
- Open `http://127.0.0.1:18789`
- Go to `Channels`
- Select `sensusai_chat_v2`
- Fill required fields (see `PARAMETERS.md`)

4. Verify status:

```bash
openclaw gateway call channels.status --json
```

Expected:
- `configured=true`
- `running=true`
- `connected=true`

## Docs

- Install guide: `INSTALL.md`
- Parameter reference: `PARAMETERS.md`

## License

MIT
