## How It Works

1. Driver app sends location and online status.
2. Backend receives and validates payload.
3. Data is exposed to client apps for live map display.
4. Clients use WebSocket for live updates and fallback logic when needed.

## Operational Goal

Provide low-latency bus visibility while keeping client behavior resilient during temporary network or socket issues.