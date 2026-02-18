# Installation Guide (OpenClaw)

## 1. Prerequisites

- OpenClaw is installed and running.
- Local gateway/UI available at `http://127.0.0.1:18789`.
- You already have device credentials from admin side:
  - `deviceId`
  - `deviceSecret`
  - `channelId` (usually `openclaw-connect-v2`)
  - `cloudUrl` (for example `https://chat-v2.sensusai.io`)

## 2. Install plugin

```bash
openclaw plugins install -l /path/to/sensusai_chat_v2
openclaw plugins enable sensusai_chat_v2
```

## 3. Configure in OpenClaw UI (recommended)

1. Open `http://127.0.0.1:18789`
2. Go to `Channels`
3. Open `sensusai_chat_v2`
4. Fill required parameters:
   - `Channel Id`
   - `Cloud Url`
   - `Device Id`
   - `Device Secret`
5. Save and apply/restart channel if prompted

## 4. Verify

```bash
openclaw plugins list
openclaw gateway call channels.status --json
```

Check `sensusai_chat_v2` is loaded and connected.

## 5. Troubleshooting

- `channel not allowed`
  - `channelId` mismatch with server-side device binding.
- `hostname could not be found`
  - wrong `cloudUrl` or DNS.
- `configured=true` but `connected=false`
  - invalid `deviceSecret` or wrong device credentials.
