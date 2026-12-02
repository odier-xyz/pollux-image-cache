# Pollux Image Cache

Pollux Image Cache is a lightweight HTTP service that provides caching for astronomical images
retrieved from CDS HiPS2FITS services and object information retrieved from SIMBAD.

It is designed to reduce latency, avoid redundant remote requests, and efficiently serve a
finite set of sky images and object lookups (e.g. galaxies) using Redis as a backend cache.

---

## Features

- Transparent caching using Redis
- HTTP API for retrieving sky images (JPEG) and object information (text)
- Automatic fallback across multiple CDS endpoints
- Deterministic cache key based on query parameters
- Designed for finite datasets with a one-year cache expiration

---

## API

### HiPS2FITS

#### Endpoint

    GET /api/hips2fits

#### Query parameters

All parameters are required.

| Parameter | Type   | Description                  |
|-----------|--------|------------------------------|
| ra        | float  | Right ascension (degrees)    |
| dec       | float  | Declination (degrees)        |
| fov       | float  | Field of view (degrees)      |
| width     | int    | Image width (pixels)         |
| height    | int    | Image height (pixels)        |

#### Example

    http://localhost:3999/api/hips2fits?ra=10.684&dec=41.269&fov=0.5&width=512&height=512

#### Response headers

- Content-Type: `image/jpeg`
- X-Cache: `cache` or `cds`

---

### SIMBAD

#### Endpoint

    GET /api/simbad/sim-id

#### Query parameters

All parameters are required.

| Parameter | Type   | Description                  |
|-----------|--------|------------------------------|
| Ident     | string | Non-empty object identifier  |

The remote query uses a fixed `output.format=ASCII`. Other query parameters are ignored.

#### Example

    http://localhost:3999/api/simbad/sim-id?Ident=M31

#### Response headers

- Content-Type: `text/plain; charset=utf-8`
- X-Cache: `cache` or `cds`

---

### Caching and fallback

Both services cache successful responses in Redis for one year. Cache keys include
all parameters used to build the remote query. `X-Cache` is `cache` on a cache hit
or `cds` on a remote fetch.

Each service starts with a randomly selected server, then tries the remaining servers
if necessary, with a 15-second timeout per server:

- HiPS2FITS: CDS Alasky and Alaskybis
- SIMBAD: Harvard, IDIA (South Africa) and CDS Strasbourg (temporarily down for maintenance)

Both services return HTTP 400 for invalid parameters and HTTP 502 if all servers fail.

---

## Architecture

Client → Pollux Image Cache → Redis → HiPS2FITS / SIMBAD servers

- Cache lookup is performed before any remote request
- On cache miss, the response is fetched and stored in Redis

---

## Installation

### Requirements

- Node.js >= 18
- Redis >= 7

### Install dependencies

    npm install

### Run

    node server.js

---

## Redis Configuration

Pollux Image Cache is designed to use Redis as a persistent cache with controlled memory usage.

### Recommended configuration

Edit your Redis configuration file (redis.conf) or apply dynamically:

    maxmemory 2gb
    maxmemory-policy allkeys-lru

### Explanation

- `maxmemory`: limits total memory usage
- `allkeys-lru`: evicts least recently used keys when memory is full

This ensures:

- Cached responses expire after one year
- Cache remains bounded in memory

---

### Optional: configure via CLI

    redis-cli CONFIG SET maxmemory 2gb
    redis-cli CONFIG SET maxmemory-policy allkeys-lru
    
Persist configuration:
    
    redis-cli CONFIG REWRITE

---

## Systemd Service

A systemd service file is provided:

    pollux-image-cache.service

### Install

    sudo cp pollux-image-cache.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable pollux-image-cache
    sudo systemctl start pollux-image-cache

### Status

    sudo systemctl status pollux-image-cache

---

## Notes

- The number of unique images depends on parameter combinations
- For optimal cache efficiency, consider quantizing input parameters
- Redis memory usage should be monitored in production

---

## Author

- Jérôme Odier

---

## License

GPL-3.0-or-later
