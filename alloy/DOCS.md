# Grafana Alloy (homelab)

Ships the Home Assistant OS system journal to Loki: Home Assistant Core, the Supervisor,
every add-on, and host logs (kernel, network). Uses the official `grafana/alloy` image.

## Configuration

| Option | Example | Meaning |
| --- | --- | --- |
| `loki_url` | `http://<loki-host>:3100/loki/api/v1/push` | Loki push endpoint |
| `host_label` | `homeassistant` | Value of the `host` label on every line |

## Labels

`host`, `job="journal"`, `unit`, `level`, `transport`, `container` (Core, Supervisor,
add-ons), and `retention="security"` on auth-related lines.

## Debug UI

Alloy's UI listens on port 12345 inside the add-on. To reach it, assign a host port under
Network in the add-on settings, then open `http://<ha-ip>:<port>`.
