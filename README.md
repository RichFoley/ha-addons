# ha-addons

Home Assistant add-ons for the homelab.

Add this repository in Home Assistant: Settings → Add-ons → Add-on Store → ⋮ →
Repositories → `https://github.com/RichFoley/ha-addons`.

| Add-on | What it does |
| --- | --- |
| [Grafana Alloy (homelab)](alloy/) | Ships the HAOS journal to Loki with the homelab's standard labels |

## Updating

Dependabot opens a PR when a newer `grafana/alloy` image exists. When merging, also bump
`version` in `alloy/config.yaml` to match; Home Assistant only offers updates when that
changes.
