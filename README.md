<p align="center"><img src="docs/banner.png" alt="OpenWeatherMap City List" width="100%"></p>

# OpenWeatherMap City List

The list of cities used by the [OpenWeatherMap](https://openweathermap.org) API, in a single JSON file:
209,579 entries with their id, name, country and coordinates. Querying the API by city id is more reliable than by name.

## Format

```json
{
  "id": 2464470,
  "name": "Tunis",
  "state": "",
  "country": "TN",
  "coord": { "lon": 10.16579, "lat": 36.81897 }
}
```

## Usage

```
https://api.openweathermap.org/data/2.5/weather?id=2464470&appid=<your key>
```

Source: OpenWeatherMap bulk city list.
