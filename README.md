# Clarigrid

Unified Python SDK for European and U.S. energy market data.

[![PyPI](https://img.shields.io/pypi/v/clarigrid)](https://pypi.org/project/clarigrid/)
[![Python](https://img.shields.io/pypi/pyversions/clarigrid)](https://pypi.org/project/clarigrid/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

---

## What it is

Clarigrid provides a single, stable Python interface to access and normalise
European and U.S. energy market data from multiple sources. All data comes back as
timezone-aware pandas DataFrames with consistent column names and units.

Built-in free providers (no API key required) include **Energy-Charts**
(Europe), **Energinet** (DK1/DK2), **SMARD** (DE), **Elia** (BE), **NESO**
(GB), **Elexon/BMRS** (GB), **ENTSOG** (EU gas), **Gas Networks Ireland**,
and **Svenska kraftnät** (Swedish cross-border flows).
Fingrid (FI), GIE AGSI/ALSI (European gas), and TenneT (NL) are also built in
and use free API keys.
For the United States, CAISO OASIS and NYISO provide no-auth market and system
data. EIA-930 provides nationwide hourly balancing-authority load, forecasts,
fuel generation, and physical interchange with a free EIA key.
Global historical meteorology and solar data are available from NASA POWER
without an API key; official U.S. hourly forecasts are available from NOAA/NWS,
and NOAA/NCEI provides daily U.S. station observations.
ENTSO-E and other key-protected sources can be configured as described in
[API key setup](#api-key-setup) below.

---

## Install

```bash
pip install clarigrid
```

For the interactive setup wizard and CLI tools:

```bash
pip install clarigrid[auth]
```

---

## Quick start

```python
import clarigrid as cg

# Free providers — no key required.
cg.connect("smard")   # DE prices, load, generation
cg.connect("elia")    # BE load, generation
cg.connect("neso")    # GB load, embedded generation
cg.connect("elexon")  # GB prices, generation mix
cg.connect("entsog")  # EU gas flows (any TSO zone)
cg.connect("energycharts")  # European prices, power, forecasts and flows
cg.connect("energinet")  # DK1/DK2 prices, power, forecasts, flows and CO2
cg.connect("redata")  # ES load, generation, capacity and cross-border flows
cg.connect("rte")  # FR load, generation, forecasts, exchanges and CO2
cg.connect("fingrid")  # FI power, forecasts, flows, balancing and CO2 (free key)
cg.connect("gie")  # European gas storage and LNG inventory (free key)
cg.connect("gni")  # IE daily gas demand by sector (no key)
cg.connect("svk")  # SE1-SE4 physical power flows (no key)
cg.connect("eia")  # US balancing-authority load, generation and flows (free key)
cg.connect("caiso")  # CAISO day-ahead hub prices (no key)
cg.connect("nyiso")  # NYISO prices, load, forecasts and fuel mix (no key)
cg.connect("nasapower")  # Global daily/hourly weather and solar data (no key)
cg.connect("nws")  # Official U.S. hourly weather forecasts (no key)
cg.connect("ncei")  # Official U.S. daily station observations (no key)
cg.connect("meteoswiss")  # Official Swiss hourly station observations (no key)

# Optional: set output timezone (default is UTC).
cg.set_timezone("Europe/Brussels")

# Fetch data — provider is chosen automatically by zone.
prices = cg.get_prices("DE", "2025-01-01", "2025-01-07")  # → smard
load   = cg.get_load("BE",   "2025-01-01", "2025-01-07")  # → elia
gen    = cg.get_generation("GB", "2025-01-01", "2025-01-07")  # → elexon
gas    = cg.get_gas_flows("BE-TSO-0001", "2025-01-01", "2025-01-07")  # → entsog
ie_gas = cg.get_gas_demand("IE", "2025-01-01", "2025-01-07")  # → gni
se_flows = cg.get_physical_flows("SE3", "2026-10-01", "2026-10-02")  # → svk
us_load = cg.get_load("CAISO", "2025-01-01", "2025-01-07")  # → eia (CISO)
np15 = cg.get_prices("CISO_NP15", "2025-01-01", "2025-01-07")  # → caiso
nyc = cg.get_prices("NYISO_NYC", "2025-01-01", "2025-01-07")  # → nyiso
weather = cg.get_weather(
    "40.7128,-74.0060",
    "2025-01-01",
    "2025-01-07",
    source="nasapower",
)
nws_forecast = cg.get_weather(
    "39.7456,-97.0892",
    "2026-09-17",
    "2026-09-18",
    source="nws",
)
ncei_daily = cg.get_weather(
    "USW00094728",
    "2025-01-01",
    "2025-01-07",
    source="ncei",
)
swiss_hourly = cg.get_weather(
    "ABO",
    "2026-11-23",
    "2026-11-24",
    source="meteoswiss",
)
```

---

## API key setup

Some providers (ENTSO-E, TenneT) require a personal API key issued by
the upstream data source.  Clarigrid supports two ways to supply these keys.

### Option 1 — ClarigGrid account (recommended)

Store all your provider keys in one place at
[clarigrid.energy/saved](https://clarigrid.energy/saved).  The SDK then
fetches them automatically using a single **ClarigGrid API key**.

**First-time setup (interactive):**

```python
import clarigrid as cg
cg.connect("entsoe")
# Opens browser → log in at clarigrid.energy → keys fetched automatically.
```

Or use the CLI:

```bash
clarigrid setup          # guided wizard for all providers
clarigrid connect entsoe # authenticate a single provider
```

**Headless / CI environments:**  set one environment variable and no
browser is ever needed:

```bash
export CLARIGRID_API_KEY=your-clarigrid-uuid
```

The SDK uses `CLARIGRID_API_KEY` to fetch all your stored provider keys
from clarigrid.energy on the first `connect()` call of each session.

**How to get a `CLARIGRID_API_KEY`:**

1. Log in at [clarigrid.energy](https://clarigrid.energy)
2. Add your provider API keys at [clarigrid.energy/saved](https://clarigrid.energy/saved)
3. Run `cg.connect("entsoe")` once in an interactive terminal — the browser
   flow logs you in and stores your `CLARIGRID_API_KEY` locally.

---

### Option 2 — Manual key entry (no account needed)

If you prefer not to use a clarigrid.energy account, set provider keys
directly. Keys are stored in `~/.config/clarigrid/.env` (permissions: 600).

**Environment variable** (recommended for CI):

```bash
export ENTSOE_API_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
export TENNET_API_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

**Config file** — add to `~/.config/clarigrid/.env`:

```
ENTSOE_API_KEY="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
TENNET_API_KEY="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

## Zone routing

Each call to `cg.connect()` registers a provider and its capability-specific
zone coverage in
an internal router.  When you call `get_prices("DE")`, the router picks the
best connected provider for that zone and dataset automatically.

Multiple `connect()` calls accumulate coverage.  If two providers both cover
the same zone/dataset pair, the **later** `connect()` call wins.

```python
cg.connect("neso")    # covers GB: load, generation
cg.connect("elexon")  # covers GB: prices, generation — overwrites generation slot

# Now: GB prices → elexon, GB load → neso, GB generation → elexon
prices = cg.get_prices("GB", "2025-01-01", "2025-01-02")
load   = cg.get_load("GB",   "2025-01-01", "2025-01-02")
```

If no connected provider covers the requested zone/dataset, a helpful error
is raised:

```
ZoneNotCoveredError: No connected provider has 'prices' data for zone 'BE'.
  Consider: cg.connect('entsoe')
```

To bypass routing and force a specific provider:

```python
df = cg.get_load("GB", "2025-01-01", "2025-01-07", source="neso")
```

---

## Output format

All functions return a `pandas.DataFrame` with:

| Property | Value |
|---|---|
| Index | `DatetimeIndex` named `utc_time`, tz-aware |
| Timezone | UTC by default; change with `cg.set_timezone()` |
| Price column | `price_mwh` |
| Load column | `load_mw` |
| Generation columns | fuel-type specific, e.g. `solar_mw`, `wind_onshore_mw`, `nuclear_mw` |
| Gas flow column | `flow_kwh_d` |
| Gas storage | inventory in `*_mwh`; daily rates in `*_mwh_d` |
| LNG inventory | `*_thousand_m3`; send-out in `*_mwh_d` |
| Cross-border columns | signed MW; imports positive, exports negative |
| Installed capacity | `*_capacity_mw`; storage energy uses `*_energy_mwh` |
| Frequency | `frequency_hz` |
| Renewable shares | `*_pct` |

Price currency is stored in `df.attrs["currency"]` (for example ``"EUR"``,
``"GBP"``, or ``"USD"``):

```python
df = cg.get_prices("DE", "2025-01-01", "2025-01-07")
print(df.attrs["currency"])  # 'EUR'
```

European zone codes follow the ENTSO-E bidding zone convention (`BE`, `DE_LU`,
`FR` ...). U.S. electricity uses EIA/NERC balancing-authority codes (`CISO`,
`ERCO`, `PJM`, `NYIS`) and explicit market hubs (`CISO_NP15`). Common aliases
(`DE` → `DE_LU`, `CAISO` → `CISO`, `ERCOT` → `ERCO`) resolve automatically.

---

## Timezone

```python
cg.set_timezone("Europe/Brussels")   # all subsequent calls return Brussels time
cg.set_timezone("UTC")               # revert to default

df = cg.get_load("BE", "2025-01-01", "2025-01-07")
# df.index is tz-aware in Europe/Brussels
```

Data is always fetched and cached as UTC.  Timezone conversion is applied
at the output boundary only.

---

## Caching

Responses are cached locally at `~/.clarigrid/cache/` as Parquet files
(requires `pip install clarigrid[cache]`), keyed by provider + dataset +
zone + date range.  Historical data is cached indefinitely; live data
expires after 1 hour by default.

```python
from clarigrid.core import cache

cache.info()           # DataFrame showing cached entries
cache.clear()          # clear all
cache.clear("smard")   # clear one provider
cache.set_live_ttl(1800)  # change live-data TTL to 30 min
```

Disable caching per call:

```python
df = cg.get_prices("DE", "2025-01-01", "2025-01-07", use_cache=False)
```

---

## CLI reference

Requires `pip install clarigrid[auth]`.

```bash
clarigrid setup                    # guided wizard — configure all providers
clarigrid connect <source>         # authenticate a single provider
clarigrid auth --show              # list configured sources (keys masked)
clarigrid auth --clear <source>    # remove key for a specific source
clarigrid auth --clear --all       # remove all stored keys
```

---

## API reference

| Function | Description |
|---|---|
| `cg.connect(provider)` | Connect provider; handles auth for key-guarded sources |
| `cg.set_timezone(tz)` | Set output timezone (IANA string, default `"UTC"`) |
| `cg.get_prices(zone, start, end, market="day_ahead", node=None)` | Electricity prices → `price_mwh`; optional node for nodal markets |
| `cg.get_load(zone, start, end)` | Actual total load → `load_mw` |
| `cg.get_generation(zone, start, end)` | Generation per fuel type → `*_mw` columns |
| `cg.get_generation_forecast(zone, start, end)` | Wind/solar generation forecast → `*_forecast_mw` |
| `cg.get_load_forecast(zone, start, end)` | Load forecast → `load_forecast_mw` |
| `cg.get_physical_flows(zone, start, end)` | Signed cross-border physical flows in MW |
| `cg.get_commercial_schedule(zone, start, end)` | Signed commercial exchanges in MW |
| `cg.get_installed_capacity(zone, start, end)` | Installed power by technology in MW |
| `cg.get_frequency(zone, start, end)` | System frequency → `frequency_hz` |
| `cg.get_renewable_share(zone, start, end)` | Renewable share in percent |
| `cg.get_co2_intensity(zone, start, end)` | Electricity carbon intensity in gCO2/kWh |
| `cg.get_co2_forecast(zone, start, end)` | Forecast carbon intensity in gCO2/kWh |
| `cg.get_gas_flows(zone, start, end)` | Gas physical flows → `flow_kwh_d` |
| `cg.get_capacity(zone, start, end)` | Firm technical gas capacity → `capacity_kwh_d` |
| `cg.get_gas_demand(zone, start, end)` | Daily gas demand by sector in GWh |
| `cg.get_gas_storage(zone, start, end)` | Gas inventory, capacity, injection and withdrawal |
| `cg.get_lng_inventory(zone, start, end)` | LNG tank inventory and terminal send-out |
| `cg.get_weather(zone, start, end)` | Weather observations / forecasts |
| `cg.status()` | Print connected providers, zones, capabilities |
| `cg.set_api_key(provider, key)` | Store a provider key locally |
| `cg.list_providers()` | List all registered provider names |
| `cg.register_provider(name, instance)` | Register an external provider |

All data functions accept:
- `source="name"` — override the router for this call only
- `use_cache=False` — bypass the local cache

---

## Built-in providers

For a new dataset, add a descriptor to `clarigrid/catalog.json` alongside its
provider tests. Use the established website slug when one exists and include a
bounded example for hosted MCP verification. The descriptors are available via
`clarigrid.catalog.dataset_descriptors()` and ship in the SDK wheel.

| Name | Data | Zones | Auth |
|---|---|---|---|
| `energycharts` | prices, load, generation, forecasts, capacity, cross-border flows, frequency, renewable share | European countries and openly licensed price zones | None |
| `energinet` | prices, load, generation, forecasts, physical flows, actual/forecast CO2 | DK1, DK2 | None |
| `elhub` | hourly metered consumption and generation by production group | NO1–NO5 | None |
| `pse` | 15-minute actual and forecast power-system load | PL | None |
| `eirgrid` | 15-minute actual system demand | IE, GB-NIR | None |
| `sfoe` | daily national load forecast with 2.5%/97.5% confidence bounds | CH | None |
| `redata` | five-minute load/forecast; daily-average generation, shares and physical flows; installed capacity | ES | None |
| `rte` | load, generation, load forecasts, physical/commercial exchanges, generation shares and CO2 | FR | None |
| `fingrid` | load, generation, forecasts, flows, NTC, capacity, frequency, CO2, imbalance and balancing | FI | Free API key |
| `gie` | daily underground gas storage and LNG terminal inventory | Europe, countries, facilities | Free API key |
| `gni` | daily gas demand by sector | IE | None |
| `eia` | hourly load, forecast, fuel generation, physical interchange and generation shares | U.S. balancing authorities and regions | Free API key |
| `caiso` | day-ahead LMP at NP15, SP15, ZP26 or an explicit node | California ISO | None |
| `nyiso` | day-ahead zonal LBMP, actual/forecast load, fuel mix and shares | New York ISO and NYISO load zones | None |
| `nasapower` | daily/hourly meteorology, precipitation, wind and solar radiation | Global point locations (`lat,lon`) | None |
| `nws` | hourly temperature, humidity, wind, cloud and precipitation-probability forecasts | U.S., territories and adjacent waters (`lat,lon`) | None |
| `ncei` | daily temperature, precipitation, wind and snow observations | U.S. GHCN-Daily stations | None |
| `metno` | temperature, pressure, humidity, cloud, wind and precipitation forecasts | Global point locations (`lat,lon`) | None |
| `fmi` | hourly temperature, humidity, pressure, wind and precipitation observations | Finnish FMI stations (`fmisid`) | None |
| `meteoswiss` | hourly temperature, humidity, pressure, wind, precipitation and sunshine observations | SwissMetNet stations (three-letter code) | None |
| `smard` | prices, load, generation | DE, AT, LU + TSO sub-zones | None |
| `elia` | load, generation | BE | None |
| `neso` | load, embedded generation, actual/forecast CO2, generation shares | GB | None |
| `elexon` | prices, generation mix | GB | None |
| `entsog` | gas flows, capacity | All ENTSOG operators | None |
| `entsoe` | prices, load, generation | All ENTSO-E bidding zones | `ENTSOE_API_KEY` |
| `tennet` | *(data fetching coming soon)* | NL | `TENNET_API_KEY` |

MET Norway uses the official
[Locationforecast 2.0](https://api.met.no/weatherapi/locationforecast/2.0/documentation)
compact forecast. Pass a global point as `lat,lon` and optionally an integer
`altitude` in metres. Coordinates are rounded to the upstream four-decimal
limit, results are normalized to UTC, and the SDK supplies the identifying
User-Agent required by MET Norway. The endpoint serves current forecasts only;
historical model data is not fetched by this provider. Reuse requires
[MET Norway attribution](https://api.met.no/doc/License).

FMI uses the official [WFS 2.0 download service](https://en.ilmatieteenlaitos.fi/open-data-manual-time-series-data)
for hourly observations from Finnish stations. Pass the numeric `fmisid` as the
zone (for example, `100971` for Helsinki Kaisaniemi). Results are normalized to
UTC and canonical weather units; FMI's `-1` no-rain marker is normalized to
zero millimetres. Reuse requires Finnish Meteorological Institute attribution
under [CC BY 4.0](https://ftp.csc.fi/pub/sci/geo/geodata/ilmatiede/FMI_terms_of_use_2018.pdf).

NCEI uses NOAA's official [Access Data Service v1](https://www.ncei.noaa.gov/support/access-data-service-api-user-documentation)
for GHCN-Daily observations from U.S. stations. Pass an 11-character station
ID such as `USW00094728`. Station calendar dates are represented at 00:00 UTC;
values use metric canonical columns. NOAA requests source attribution for its
[public-domain material](https://www.noaa.gov/office-education/outreach-communication/faq).

MeteoSwiss uses the official [SwissMetNet STAC collection](https://opendatadocs.meteoswiss.ch/a-data-groundbased/a1-automatic-weather-stations)
for hourly observations from Swiss automatic stations. Pass a three-letter
station code such as `ABO` for Adelboden. Windows-1252 source files and
interval-end timestamps are normalized to canonical columns and UTC. Reuse is
commercial and non-commercial under [CC BY 4.0](https://opendatadocs.meteoswiss.ch/general/terms-of-use)
with the attribution `Source: MeteoSwiss`.

EirGrid uses the official [Smart Grid Dashboard](https://www.smartgriddashboard.com/all/demand/)
JSON feed for 15-minute Republic of Ireland and Northern Ireland system demand.
The feed is keyless, timestamps are normalized from the dashboard's UTC values,
and reuse requires the attribution `Supported by EirGrid Group Data` under the
[EirGrid Group Open Data Licence](https://www.smartgriddashboard.com/all/open-data-license/).
SFOE uses the Swiss Federal Office of Energy's versioned
[Energy Dashboard public API](https://energiedashboard.ch/api/swagger-ui/index.html)
for the SDSC national electricity-consumption forecast. Source values are daily
GWh and are exposed as DST-aware daily-average MW in `load_forecast_min_mw`,
`load_forecast_mw`, and `load_forecast_max_mw`. Reuse is commercial and
non-commercial with mandatory source attribution under the
[opendata.swiss terms](https://opendata.swiss/en/terms-of-use#terms_by).

Keys for `entsoe` and `tennet` are issued by the respective upstream provider.
Store them via a [clarigrid.energy](https://clarigrid.energy) account or
set them manually as described in [API key setup](#api-key-setup).

---

## Architecture

```
clarigrid/
├── __init__.py           # public surface: connect, get_prices, set_timezone, …
├── _auth.py              # KeyState machine, auth flows, provider key registry
├── _keystore.py          # ~/.config/clarigrid/.env  read/write (chmod 600)
├── _browser_flow.py      # browser-based OAuth flow (localhost callback server)
├── cli.py                # clarigrid CLI (setup, connect, auth)
├── core/
│   ├── api.py            # top-level functions — routing + normalisation
│   ├── router.py         # ZoneRouter — (zone, capability) → provider
│   ├── session.py        # runtime state: router, connected map, output TZ
│   ├── normalise.py      # canonical column names + unit normalisation
│   ├── registry.py       # register_provider / get_provider
│   ├── interface.py      # DataProvider ABC ← providers implement this
│   ├── cache.py          # filesystem Parquet cache
│   ├── config.py         # legacy key store (~/.clarigrid/keys.toml)
│   ├── exceptions.py     # exception hierarchy
│   └── types.py          # shared constants, zone aliases
├── providers/
│   ├── smard.py          # Bundesnetzagentur SMARD (DE)
│   ├── energycharts.py   # Fraunhofer ISE Energy-Charts (Europe)
│   ├── energinet.py      # Energinet Energi Data Service (DK1/DK2)
│   ├── redata.py         # Red Electrica REData (ES)
│   ├── rte.py            # RTE Eco2mix (FR)
│   ├── elia.py           # Elia Open Data (BE)
│   ├── neso.py           # NESO Data Portal (GB)
│   ├── elexon.py         # Elexon BMRS (GB)
│   ├── eia.py            # EIA-930 balancing-authority operations (US)
│   ├── caiso.py          # CAISO OASIS day-ahead prices (US)
│   ├── nyiso.py          # NYISO prices, load, forecasts and fuel mix (US)
│   ├── nasapower.py      # NASA POWER meteorology and solar data (global)
│   ├── nws.py            # NOAA/NWS hourly grid forecasts (US)
│   ├── ncei.py           # NOAA/NCEI daily station observations (US)
│   ├── metno.py          # MET Norway global point forecasts
│   ├── fmi.py            # FMI hourly station observations (Finland)
│   └── entsog.py         # ENTSOG Transparency Platform (EU gas)
└── utils/
    ├── time.py           # parse_dt, normalise_index
    └── validation.py     # resolve_zone, validate_date_range
```

### Plugin system

External providers subclass `DataProvider`, declare their `zones()` and
`capabilities()`, and self-register on import. Providers whose capabilities
have different geographical coverage can additionally override
`capability_zones()`:

```python
from clarigrid.core.interface import DataProvider
from clarigrid.core.registry import register_provider
import pandas as pd

class NordpoolProvider(DataProvider):
    def zones(self) -> set[str]:
        return {"NO1", "NO2", "SE1", "SE2", "DK1", "DK2", "FI"}

    def capabilities(self) -> set[str]:
        return {"prices"}

    def get_prices(self, zone, start, end, **kwargs) -> pd.DataFrame: ...

register_provider("nordpool", NordpoolProvider())
```

After `cg.connect("nordpool")`, calls to `cg.get_prices("NO1", …)` route
to this provider automatically.

---

## Development

```bash
git clone https://github.com/clarigrid/clarigrid
cd clarigrid
pip install -e ".[dev]"
pytest
ruff check .
mypy clarigrid
```

---

## License

Apache 2.0 — see [LICENSE](LICENSE).

Copyright (c) 2026 Alexander Hoogsteyn.
