<div align="center">

# NPR Parkeren

**One Home Assistant config entry per Dutch municipality: regulated parking zones, the tariff and maximum stay in force right now, and municipal traffic decisions.**

[![HACS](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![HA](https://img.shields.io/badge/Home%20Assistant-2025.1.0+-blue.svg)](https://www.home-assistant.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/DonTranQuiL/NPR-Parkeren-for-Home-Assistant)](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/releases)
[![Issues](https://img.shields.io/github/issues/DonTranQuiL/NPR-Parkeren-for-Home-Assistant)](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/issues)
[![hassfest](https://img.shields.io/github/actions/workflow/status/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/hassfest.yaml?label=hassfest&style=for-the-badge)](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/actions/workflows/hassfest.yaml)
[![HACS Validation](https://img.shields.io/github/actions/workflow/status/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/hacs.yaml?style=for-the-badge&label=HACS%20VALIDATION&color=5dbb0f)](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/actions)
[![Tests](https://img.shields.io/github/actions/workflow/status/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/pytest.yml?style=for-the-badge&label=TESTS&color=5dbb0f)](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/actions)
[![Code Checks](https://img.shields.io/github/actions/workflow/status/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/codechecker.yml?style=for-the-badge&label=CODE%20CHECKS&color=5dbb0f)](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/actions)
[![CodeQL](https://img.shields.io/github/actions/workflow/status/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/codeql.yml?style=for-the-badge&label=CodeQL)](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/actions/workflows/codeql.yml)
[![Ruff](https://img.shields.io/badge/code%20style-ruff-000000?style=for-the-badge)](https://github.com/astral-sh/ruff)
[![Maintainer](https://img.shields.io/badge/maintainer-%40DonTranQuiL-007ec6?style=for-the-badge)](https://github.com/DonTranQuiL)
[![Discord](https://img.shields.io/badge/Discord-join%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/qaHPTTKHae)
[![Liberapay patrons](https://img.shields.io/liberapay/patrons/Malosaaa.svg?logo=liberapay&style=for-the-badge)](https://liberapay.com/Malosaaa/donate)
[![Liberapay goal](https://img.shields.io/liberapay/goal/Malosaaa.svg?logo=liberapay&style=for-the-badge)](https://liberapay.com/Malosaaa/donate)

</div>

## What it does

NPR Parkeren reads the Nationaal Parkeer Register on RDW open data for a single municipality and the official gazette (Gemeenteblad). It shows paid parking, permit zones, blue zones, garages and lots; the tariff and maximum stay that apply at the current weekday and time; whether your coordinates are inside a zone; and recent traffic decisions. Full polygons stay in the coordinator cache. Entities publish a centroid and at most twelve ring points.

## Install

### Marketplace (Home Assistant 2026.11 and newer, recommended)

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DonTranQuiL&repository=NPR-Parkeren-for-Home-Assistant&category=integration)

1. In Home Assistant, go to **Settings > Marketplace** and search for **NPR Parkeren** (or use the button above).
2. Open it and select **Install**. The setup starts right away, no restart needed.
3. Enter the municipality name, the latitude and longitude to test, and a radius.

### HACS (Home Assistant before 2026.11)

**NPR Parkeren** is in the **HACS default list**, so you can install it straight from the HACS store:

1. Open **HACS** in your sidebar and search for **NPR Parkeren**.
2. Open it and click **Download**.
3. **Restart Home Assistant.**
4. Settings → Devices & services → Add Integration → **NPR Parkeren**
5. Enter the municipality name, the latitude and longitude to test, and a radius. The area manager is looked up during setup. The same municipality cannot be added twice.

<details>
<summary>Fallback: add as a custom repository</summary>

If NPR Parkeren does not show up in the HACS search (yet), click the three dots (⋮) in the top right of HACS → **Custom repositories**, paste `https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant` with category **Integration**, click **Add**, then continue with step 2.

</details>

## Lovelace card

The card ships with the integration and is available as soon as the integration is installed: there is nothing to copy and no resource to add. It is served from the integration itself and registered once, no matter how many municipalities you add. After installing or updating, restart Home Assistant, do a hard refresh of your browser, and add the card:

```yaml
type: custom:npr_parkeren-card
entity: sensor.npr_parkeren_kerkrade_overview
title: Parking near home
```

Adjust the entity id to the overview sensor of your config entry.

If you copied `npr_parkeren-card.js` to `/config/www/` and added a `/local/npr_parkeren-card.js` resource with an earlier version, remove that resource under **Settings → Dashboards → Resources** and delete the old file.

## Recorder

The overview sensor's large attributes (zones, decisions, history) are excluded from the recorder automatically, so no `configuration.yaml` changes are needed.

## Options

| Option | Default | Notes |
|--------|---------|-------|
| `scan_interval` | 900 s | Minimum 300. Gazette is fetched every poll. |
| `radius_km` | 2.0 | Centre is the latitude and longitude from setup. |
| `max_map_markers` | 25 | Pins outside the cap are removed immediately. |
| `keyword` | verkeersbesluit | Extra term. The default searches the rubriek verkeersbesluit of -mededeling. Use parkeerverbod to narrow. |
| `enable_markers` | true | Device-tracker pins, colored by usage. |

NPR tables are filtered to the area manager of the entry and cached for 12 hours. A failed poll keeps the last good payload.

## Entities

| Entity | Role |
|--------|------|
| `sensor.*_overview` | Zones in radius, plus the attributes the card reads |
| `sensor.*_zones_in_radius` | Count |
| `sensor.*_regulated_here` | The location answer: inside a zone, tariff, maximum stay |
| `sensor.*_latest_decision` | Newest gazette item that names this municipality |
| `sensor.*_decision_count` | Count |
| `sensor.*_consecutive_errors` | Diagnostic |
| `sensor.*_last_update_status` | Diagnostic |
| `sensor.*_last_update_time` | Diagnostic timestamp |
| `text.*_watchlist` | Comma-separated streets |
| `device_tracker.*` | Map pins (optional) |
| `button.*_refresh` | Manual refresh |

A new decision that mentions a watched street fires `npr_parkeren_decision` on the event bus. Publication dates come from the feed. The integration does not invent start or end dates.

Service `npr_parkeren.refresh` refreshes every configured municipality.

## Security & Privacy

- **Automated security scanning:** Continuously scanned on every commit, pull request, and weekly schedule with [GitHub CodeQL](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/actions/workflows/codeql.yml) and **Dependabot** vulnerability alerts.
- **No telemetry or tracking:** This integration does not collect analytics or phone home — it only communicates with its configured data source and your local Home Assistant instance.
- **Responsible disclosure:** Private vulnerability reporting is enabled. See [SECURITY.md](https://github.com/DonTranQuiL/NPR-Parkeren-for-Home-Assistant/security/policy) to report a security issue privately.

## Disclaimer

RDW publishes the Nationaal Parkeer Register as open data on [opendata.rdw.nl](https://opendata.rdw.nl). Official publications come from [zoek.officielebekendmakingen.nl](https://zoek.officielebekendmakingen.nl). Use of both sources is subject to the upstream terms of use of RDW open data and overheid.nl / Officiële bekendmakingen. This integration is unofficial and is not affiliated with RDW, a municipality, or the Dutch government. The gazette index is loose: a neighbouring municipality can appear in the raw feed, so items are kept only when the title or description contains the configured municipality. Tariffs and decisions can be delayed or incomplete. Check the sign and the official publication before you rely on them.

**Credit:** RDW open data (NPR) and Officiële bekendmakingen.

## Built by AI

This integration was created entirely by AI and is maintained by AI.

## Support

Everything here is free and open source. If it saves you time, you can support the work:

<a href="https://ko-fi.com/DonTranQuiL"><img alt="Support me on Ko-fi" src="https://ko-fi.com/img/githubbutton_sm.svg" height="30"></a> <a href="https://liberapay.com/Malosaaa/donate"><img alt="Donate using Liberapay" src="https://liberapay.com/assets/widgets/donate.svg"></a>

## License

MIT © DonTranQuiL
