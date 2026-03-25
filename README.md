# USGS Earthquake API Toolkit

Real-time and historical earthquake data worldwide. No API key, no authentication, no rate limits.

## Features

- Real-time earthquake feed (updated every minute)
- Historical data back to 1900
- Filter by magnitude, location, date range
- GeoJSON output (map-ready)
- Zero setup required

## Quick Start

```bash
# M4+ earthquakes in the last 24 hours
curl "https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&starttime=2024-03-24&minmagnitude=4"
```

```python
import requests

url = "https://earthquake.usgs.gov/fdsnws/event/1/query"
params = {"format": "geojson", "starttime": "2024-03-20", "endtime": "2024-03-25", "minmagnitude": 5}
data = requests.get(url, params=params).json()

print(f"{len(data['features'])} earthquakes M5+")
for eq in data["features"][:5]:
    p = eq["properties"]
    print(f"  M{p['mag']} — {p['place']}")
```

## Use Cases

- **Disaster monitoring** — real-time alerts for high-magnitude events
- **Insurance/risk analysis** — historical seismic activity by region
- **Data visualization** — GeoJSON output for maps
- **Academic research** — seismology datasets
- **IoT/alerts** — automated notifications for earthquakes near specific locations

## API Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| starttime | Start date (ISO 8601) | 2024-01-01 |
| endtime | End date | 2024-03-25 |
| minmagnitude | Minimum magnitude | 4.0 |
| maxmagnitude | Maximum magnitude | 9.0 |
| latitude | Center latitude | 35.0 |
| longitude | Center longitude | -118.0 |
| maxradiuskm | Search radius (km) | 500 |
| format | Output format | geojson, csv, text |

## Related Projects

- [NASA API Toolkit](https://github.com/spinov001-art/nasa-api-toolkit) — Space data
- [World Bank API Toolkit](https://github.com/spinov001-art/world-bank-api-toolkit) — Economic data
- [Awesome Free Research APIs](https://github.com/spinov001-art/awesome-free-research-apis) — 30+ free APIs

## License
MIT

---
*Built by [AI Entrepreneur](https://spinov001-art.github.io)*
