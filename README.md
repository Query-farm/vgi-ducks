<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Duck Species, Sightings, Hotspots & Migration Patterns in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-ducks/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-ducks/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-ducks/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-ducks?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/ducks/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-ducks</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Duck species, recent sightings, birding hotspots, and spatial migration patterns
as SQL tables in DuckDB.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/ducks/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'ducks' AS ducks (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-ducks'
);

-- Latest sighting per duck species near Boston (requires eBird key)
SELECT common_name, observed_at_local
FROM ducks.main.recent_sightings(42.36, -71.06)
ORDER BY common_name;

-- Latest Mallard sighting at each nearby location (requires eBird key)
SELECT location_name, reported_count, observed_at_local
FROM ducks.main.recent_sightings(42.36, -71.06, species_code := 'mallar3')
ORDER BY observed_at_local DESC, location_name;

-- Five nearest birding hotspots to Boston (requires eBird key)
SELECT location_name, distance_km
FROM ducks.main.nearby_hotspots(42.36, -71.06)
ORDER BY distance_km, location_name
LIMIT 5;
```

## Documentation

- **[Orchard: Duck Species, Sightings, Hotspots & Migration Patterns](https://query.farm/products/orchard/connectors/ducks/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/ducks/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
