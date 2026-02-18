# Parameters Reference

This plugin supports single-account and account-list styles. In most cases, fill one default account.

## Required Parameters

| Field | Required | Example | Notes |
|---|---|---|---|
| `enabled` | yes | `true` | Must be true to run |
| `channelId` | yes | `openclaw-connect-v2` | Must match server-side binding |
| `cloudUrl` | yes | `https://chat-v2.sensusai.io` | Plugin auto-normalizes to `wss://.../ws/device` |
| `deviceId` | yes | `openclaw_mac_01` | Assigned from admin |
| `deviceSecret` | yes | `<YOUR_DEVICE_SECRET>` | Sensitive, never commit |

## Optional Tuning Parameters

| Field | Default |
|---|---|
| `heartbeatMs` | `20000` |
| `reconnectMs` | `2000` |
| `reconnectInitialMs` | `2000` |
| `reconnectMaxMs` | `30000` |
| `reconnectFactor` | `1.8` |
| `reconnectJitter` | `0.25` |
| `maxQueueSize` | `500` |
| `idleTimeoutMs` | `120000` |
| `connectProbeTimeoutMs` | `2500` |
| `wsPingMs` | `25000` |

## Example Config Snippet

```json
{
  "channels": {
    "sensusai_chat_v2": {
      "enabled": true,
      "channelId": "openclaw-connect-v2",
      "cloudUrl": "https://chat-v2.sensusai.io",
      "deviceId": "openclaw_mac_01",
      "deviceSecret": "<YOUR_DEVICE_SECRET>",
      "heartbeatMs": 20000,
      "reconnectMs": 2000,
      "reconnectInitialMs": 2000,
      "reconnectMaxMs": 30000,
      "reconnectFactor": 1.8,
      "reconnectJitter": 0.25,
      "maxQueueSize": 500,
      "idleTimeoutMs": 120000,
      "connectProbeTimeoutMs": 2500,
      "wsPingMs": 25000
    }
  }
}
```

## Security Rules (Public Repo)

Never commit:
- real `deviceSecret`
- real tokens
- any cloud/admin secret values

Only commit placeholders.
