# Parkhausradar München API: OpenAPI documentation

Unofficial OpenAPI 3.1 description of the data API behind
[parkhausradar.muenchen.de](https://parkhausradar.muenchen.de/), which shows live free-space counts of
10 public parking garages in Munich's city centre. It was reverse-engineered from the web app and checked
against the live service on 2026-11-30.

| File | What it is |
|---|---|
| [`openapi.yaml`](openapi.yaml) | The spec: one endpoint, all query options, full schemas, real example responses |
| [`docs/index.html`](docs/index.html) | Swagger UI, with pre-listed example requests/responses and "Try it out" |
| [`.spectral.yaml`](.spectral.yaml) | Lint ruleset: the IBM ruleset minus style rules that conflict with the SensorThings standard |

## The API in one paragraph

The site talks to a **FROST-Server** ([OGC SensorThings API v1.1](https://docs.ogc.org/is/18-088/18-088.html))
through an allow-listed proxy. Only **`GET https://parkhausradar.muenchen.de/api/frost/v1.1/Things`** is
exposed; every other path is a 404. No key or cookie is needed. Everything else is reached through `$expand`:

```
Thing (garage, e.g. "P3 Salvatorplatz", properties {pNumber, address, operatorUrl})
 ├─ Locations     type = garage | entrance            (GeoJSON points)
 └─ Datastreams   type = freeSpaces | capacity
     └─ Observations { phenomenonTime, result }       (one per minute since 2026-11-10)
```

## Current occupancy of every garage

```sh
curl -s 'https://parkhausradar.muenchen.de/api/frost/v1.1/Things' -G \
  --data-urlencode '$select=name' \
  --data-urlencode '$expand=Datastreams($select=properties;$expand=Observations($top=1;$orderby=phenomenonTime desc;$select=phenomenonTime,result))'
```

```python
import json, urllib.parse, urllib.request

query = urllib.parse.urlencode({  # encodes every special character, which the server requires
    "$select": "name",
    "$expand": "Datastreams($select=properties;$expand=Observations($top=1;$orderby=phenomenonTime desc;$select=phenomenonTime,result))",
})
req = urllib.request.Request(
    f"https://parkhausradar.muenchen.de/api/frost/v1.1/Things?{query}",
    headers={"User-Agent": "my-parking-script/1.0"},  # an empty User-Agent is blocked by the firewall
)
for thing in json.load(urllib.request.urlopen(req))["value"]:
    latest = {ds["properties"]["type"]: ds["Observations"][0] for ds in thing["Datastreams"] if ds["Observations"]}
    free, cap = latest["freeSpaces"]["result"], latest["capacity"]["result"]
    print(f"{thing['name']:<25} {free:>4} / {cap:<4} free  ({1 - free / cap:.0%} occupied, {latest['freeSpaces']['phenomenonTime']})")
```

More ready-made queries (one garage, history, time windows, geo search, GeoJSON/CSV output) are in the
operation description of `openapi.yaml` and in Swagger UI.

## Gotchas (details in the spec)

- **Encode query values completely** (`encodeURIComponent`, `urlencode`, `curl --data-urlencode`).
  A value that mixes a literal `=` with `%xx` escapes is not decoded, and the request fails with a 400.
- **Unknown query parameters cause a 400.**
- **`@iot.selfLink`/`@iot.nextLink` point at the unreachable upstream** `https://sdi.muenchen.de/FROST-Server/v1.1/…`.
  - For top-level paging, rewrite `…/Projects(1)/Things` to the proxy URL.
  - Page nested Observations with `$top`/`$skip` or a time filter inside `$expand`.
- **Limits.** Nested collections return 100 entries by default and at most 10000.
- **Ordering.** Observations come oldest first unless you add `$orderby=phenomenonTime desc`.
- **Geo filters** (`geo.distance`, `st_within`) work in degrees, not metres.
- **CORS.** `Access-Control-Allow-Origin: *` is sent for simple GETs. `OPTIONS` preflights are blocked (503).
- **Staleness.** The web app treats a reading older than 15 min as stale.
- **Fair use.** Data updates once a minute, so don't poll faster than that.

## Browse the docs (Swagger UI)

```sh
python3 -m http.server 8000   # from this folder
open http://localhost:8000/docs/
```

Every request and response example from the spec is listed there. "Try it out" calls the live API
directly from the browser, which works because the server allows any origin.

## Validation

```sh
npm i --no-save ibm-openapi-validator@1.38.9 @ibm-cloud/openapi-ruleset@1.33.18
npx lint-openapi -r .spectral.yaml openapi.yaml
uvx schemathesis run openapi.yaml \
  --url https://parkhausradar.muenchen.de/api/frost/v1.1 \
  --rate-limit 1/s -n 25 --checks all \
  --exclude-checks positive_data_acceptance   # property-based fuzzing against the live API
```

Please keep the rate limit; this is the City of Munich's production service.

### Results (2026-11-30, Schemathesis 4.34.4, IBM validator 1.38.9)

- **Lint.** `openapi.yaml passed the validator` (0 errors, 0 warnings). `.spectral.yaml` switches off only IBM
  house-style rules that conflict with the SensorThings standard or OpenAPI 3.1, and the reason for each is commented
  in the file.
- **Schemathesis.** All captured examples pass, and **no response violates the schema**. Four fuzz runs (about 550 requests)
  turned up undocumented behaviour that is now in the spec:
  - the gateway's `parameter pollution` error body for repeated parameters
  - negative `$top` is accepted, negative `$skip` is rejected
  - empty parameter values are rejected
  - an empty GeoJSON page has no `features` key
  - the firewall answers other HTTP methods with a 503 and no 405
- **Expected remaining failures.** These come from the infrastructure in front of the API, not from the spec:

  | Check | Cause |
  |---|---|
  | ST101 server error / ST204 undeclared method | The F5 firewall answers control characters in the query, and methods like `TRACE`, with a **503** HTML page. |
  | ST104 missing Content-Type / ST109 not JSON | A query parameter *name* with control or non-ASCII bytes gets a **400 with an empty body**. |
  | ST202 valid request rejected *(excluded above)* | `$select`/`$expand`/`$filter`/`$orderby` are a free-form query language. Arbitrary schema-valid strings such as `$expand=0` are, correctly, 400s. |
