# fakexlab-api-client

A client for the FakeXLab free fake data API — fictional identity and address records for testing.

- Website: https://fakexlab.com
- API page: https://fakexlab.com/fake-data-api/

## Endpoint

```
GET https://fakexlab.com/wp-json/fakexlab/v1/records?count=10&country=US&type=identity
```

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

## License

MIT License. See the [LICENSE](LICENSE) file for details.
