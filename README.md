# fakexlab-api-client

A client for the FakeXLab free fake data API — fictional identity and address records for testing across **51 countries**. No sign-up and no authentication.

- Website: https://fakexlab.com
- API page: https://fakexlab.com/fake-data-api/
- OpenAPI 3.0 spec: [openapi.yaml](openapi.yaml)

## Endpoint

```
GET https://fakexlab.com/wp-json/fakexlab/v1/records?count=10&country=US&type=identity
```

## Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `count` | integer 1-100 | `10` | Number of records (values above 100 are capped at 100) |
| `country` | string | `US` | One of the 51 country codes below (`UK` also accepts `GB`); an invalid country returns HTTP 400 |
| `type` | identity / address | `identity` | Identity (name, email, phone, username + address) or address only |
| `gender` | female / male | - | First names are drawn from gender-specific pools |
| `age_min` / `age_max` | integer | `18` / `75` | Age range in years; `date_of_birth` and `age` stay consistent |
| `seed` | integer | - | Same seed returns the same records, for reproducible tests |
| `inc` | string | - | Comma-separated field names to include only, e.g. `inc=full_name,email,city` |
| `exc` | string | - | Comma-separated field names to exclude, e.g. `exc=password,avatar_color` |

### 51 supported countries

`US, UK (or GB), CA, AU, DE, IN, PK, BD, FR, ES, IT, NL, BE, CH, AT, IE, PT, SE, NO, DK, FI, PL, CZ, HU, GR, TR, AE, SA, QA, KW, EG, NG, KE, ZA, MA, DZ, GH, JP, KR, CN, SG, MY, ID, TH, VN, PH, NZ, BR, MX, AR, CL`

## Response

JSON with `count`, `country` and a `records` array. Each record's `geo_coordinates` always equals that same record's `latitude` and `longitude` (for example `"41.8977, -87.6432"` for a Chicago record), and coordinates match the returned city.

Free limit: 60 requests per minute per IP address (HTTP 429 beyond that). CORS is open for GET requests.

## Python example

```python
import requests

response = requests.get(
    "https://fakexlab.com/wp-json/fakexlab/v1/records",
    params={"count": 10, "country": "US", "type": "identity"},
)
response.raise_for_status()
records = response.json()
print(records)
```

## JavaScript example

```javascript
const response = await fetch(
  "https://fakexlab.com/wp-json/fakexlab/v1/records?count=10&country=US&type=identity"
);
const records = await response.json();
console.log(records);
```

Fictional test data only — never email or use generated details as real contact information.

## License

MIT License. See the [LICENSE](LICENSE) file for details.
