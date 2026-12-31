<p align="center"><img src="assets/banner.svg" width="100%" alt="Street lights and signals: 11,892 API endpoints for AI agents. agentpopulation.com."></p>

# Street lights and signals API endpoints

**11,892 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,455 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Street_lights_and_signals_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 11,892.

Selection rule: rows whose title contains one of these words: `light, lights, streetlight, signal, signals`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Street_lights_and_signals_API_Endpoints_AgentPopulation_part01.csv.gz` | 11,892 |
| `data/Street_lights_and_signals_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Street_lights_and_signals_API_Services_AgentPopulation.csv` | 2,455 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization 6EuFgO4fLTqfNOhu | services9.arcgis.com | 701 |
| spatialsolutions.hamilton.ca | spatialsolutions.hamilton.ca | 267 |
| ArcGIS organization wTVXU4bN6ebgr0vb | services8.arcgis.com | 260 |
| ArcGIS organization utVR6GjejYAZciWt | services1.arcgis.com | 155 |
| ArcGIS organization HVjI8GKrRtjcQ4Ry | services3.arcgis.com | 153 |
| maps.metrolinx.com | maps.metrolinx.com | 92 |
| maps.cityofdubuque.org | maps.cityofdubuque.org | 75 |
| maps2.dcgis.dc.gov | maps2.dcgis.dc.gov | 74 |
| ArcGIS organization ImYoiBnIj5kSaAsi | services3.arcgis.com | 72 |
| Alvarez Engineers, Inc. (ArcGIS Online) | services5.arcgis.com | 72 |

## Examples

- [Underground\_Signal\_Interconnect](https://data.cityofberkeley.info/resource/gymg-w5u8.json?$limit=5) · data.cityofberkeley.info · 2026-12-16
- [Streetlight Request](https://services1.arcgis.com/qr14biwnHA6Vis6l/arcgis/rest/services/StreetlightProblem/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization qr14biwnHA6Vis6l · 2026-12-17
- [Traffic Signal Pole V](https://services2.arcgis.com/jCPZmQjF0kIPAohC/arcgis/rest/services/PHX_ITS_Demo/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization jCPZmQjF0kIPAohC · 2026-12-19
- [R7 DWC Ped Light](https://services1.arcgis.com/tp9wqSVX1AitKgjd/arcgis/rest/services/AHSC_Round_7_gdb/FeatureServer/29/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Los Angeles Department of Transportation (ArcGIS Online) · 2026-12-20
- [Light\_Web\_Map / Meter Box](https://arcgis.herriman.gov/arcgis/rest/services/Light_Web_Map/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · arcgis.herriman.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 11,574, xml 131, geojson 97, csv 90.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
