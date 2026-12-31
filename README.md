<p align="center"><img src="assets/banner.svg" width="100%" alt="Population: 33,243 API endpoints for AI agents. agentpopulation.com."></p>

# Population API endpoints

**33,243 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,714 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Population_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 33,243.

Selection rule: rows whose title contains one of these words: `population, poblacion, bevolking, demographic, demographics`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Population_API_Endpoints_AgentPopulation_part01.csv.gz` | 33,243 |
| `data/Population_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Population_API_Services_AgentPopulation.csv` | 2,714 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| api.uis.unesco.org | api.uis.unesco.org | 1,058 |
| data.gov.sg | data.gov.sg | 945 |
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 773 |
| ArcGIS organization bB9Y1bGKerz1PTl5 | services2.arcgis.com | 733 |
| data.ssb.no | data.ssb.no | 506 |
| ArcGIS organization 2yAm9dFr5Sk8XULx | services7.arcgis.com | 481 |
| andmed.stat.ee | andmed.stat.ee | 479 |
| api.scb.se | api.scb.se | 466 |
| ArcGIS organization 0MSEUqKaxRlEPj5g | services1.arcgis.com | 358 |
| www.censtatd.gov.hk | www.censtatd.gov.hk | 309 |

## Examples

- [2012 Census - Population By Mode Of Transportation (Neighbourhood)](https://data.edmonton.ca/resource/24yu-behb.json?$limit=5) · data.edmonton.ca · 2026-12-16
- [Population Density In Progress AH WFL1](https://services7.arcgis.com/EXxkqxLvye8SbupH/arcgis/rest/services/Population_Density__In_Progress__WFL1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization EXxkqxLvye8SbupH · 2026-12-17
- [sin poblacion](https://services.arcgis.com/JZxvGBwvCaXCwa4l/arcgis/rest/services/AMSA_IAV_BASE_Y_AMSA/FeatureServer/18/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Centro de Inteligencia Territorial UAI (ArcGIS Online) · 2026-12-17
- [Population Density (persons/sq mile)](https://services6.arcgis.com/rX5atNlsxFq7LIpv/arcgis/rest/services/Health_Care_Clinics_ReneGarcia_WFL1/FeatureServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization rX5atNlsxFq7LIpv · 2026-12-19
- [MFRI/Demographics / White not Hispanic](https://pcrdgis.agriculture.purdue.edu/arcgis/rest/services/MFRI/Demographics/MapServer/68/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · pcrdgis.agriculture.purdue.edu · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 32,032, xml 519, csv 498, geojson 194.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
