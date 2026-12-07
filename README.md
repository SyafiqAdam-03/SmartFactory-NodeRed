# Smart Factory — Node-RED simulation

[![Version](https://img.shields.io/github/v/tag/SyafiqAdam-03/smart-factory-nodered?label=version&color=0e8a16)](https://github.com/SyafiqAdam-03/smart-factory-nodered/tags)
[![Node-RED](https://img.shields.io/badge/Node--RED-3.1.3-8f0000)](#)
[![Platform](https://img.shields.io/badge/platform-IRIV%20PiControl%20CM4-blue)](#)

Node-RED flow that simulates the factory side of the **Smart Factory Quality
& Inventory Ecosystem**, a UTHM final-year project (BBN31704 / BBN31804).

It runs on the IRIV PiControl and pushes simulated deliveries, production
output and inventory levels into the local Express API, which stores them in
MongoDB and mirrors them to Supabase.

> **Part of a three-repository project**
> [`smart-factory-nodered`](https://github.com/SyafiqAdam-03/smart-factory-nodered) ·
> [`smart-factory-local`](https://github.com/SyafiqAdam-03/smart-factory-local) ·
> [`smart-factory-cloud`](https://github.com/SyafiqAdam-03/smart-factory-cloud)

```text
Node-RED (this repo)  ->  Express API :4000  ->  MongoDB  ->  Supabase
   manual buttons          smart-factory-local            smart-factory-cloud
```

## System architecture

![System architecture](docs/workflow.svg)

The end-to-end workflow, including the quality gate, the photo upload path and
the role matrix, is in [docs/WORKFLOW.md](docs/WORKFLOW.md).

## What is in the flow

Tab **Smart Factory Input**, five inject buttons:

| Button | Node | Action |
|---|---|---|
| Send Delivery | `inj1` | POST /api/deliveries with random test results |
| Send Production | `inj2` | POST /api/production |
| Send Inventory | `inj3` | POST /api/inventory |
| Send ALL 3 | `inj4` | all of the above in one go |
| Load demo scenario | `inj5` | the fixed DLV-8001/8002/8003 demo set |

Function nodes `fn1`..`fn4` build the payloads and set `msg.url`.
`http1` posts to the API and `dbg1` shows the response.

Random deliveries use `batchNo = "DLV-" + last 8 digits of Date.now()`,
so the numbers look out of order — they wrap roughly every 28 hours.
That is expected, not a bug.

## Requirements

- Node-RED 3.1.3 on the IRIV (pre-installed systemd service).
- The API from `smart-factory-local` running on `localhost:4000`.
- The API key that matches `NODERED_API_KEY` in the API's `.env`.

## Import

1. Open the editor: `http://<iriv-address>:1880`
2. Menu -> Import -> select `flows.json` -> Import to a new flow.
3. Set the API key (see below).
4. Deploy.
5. Open the dashboard at `http://<iriv-address>:1880/ui`.

Do **not** start `node-red` by hand; it is a systemd service.

## The API key — read this before committing

The function nodes contain `const KEY = 'change-this-key'`. That value
must equal `NODERED_API_KEY` in the backend `.env`.

Never commit a real key to this repository. Before pushing, either:

- keep the placeholder, or
- replace the constant with `env.get('NODERED_API_KEY')` and set the
  variable in `settings.js` / the systemd unit (preferred).

The same key appears in **four** function nodes. If you change it in one,
change all four, and restart the API so `.env` and the flow agree.

## Data the flow sends

Delivery (POST /api/deliveries, header `x-api-key`):

```json
{ "batchNo": "DLV-12345678", "sku": "WD-BLU-1TB-001",
  "productName": "WD Blue 1TB Internal HDD", "productType": "HDD",
  "supplier": "Assembly Plant A", "qty": 120, "badSectorCount": 0 }
```

SSD deliveries send `thermalPeakC` and `throttleEvents` instead of
`badSectorCount`. The API decides `pending` / `passed` / `quarantined`.

## Demo scenario

`inj5` recreates:

- DLV-8001 — Blue HDD, passed (0 bad sectors)
- DLV-8002 — Black SSD, quarantined (84 C, 7 throttle events)
- DLV-8003 — Blue HDD, pending

Delivery numbers are unique, so run it once per database reset
(`reset.sh` in `smart-factory-local`), otherwise the API rejects the
duplicates.

## Notes

- The editor has no login configured. Do not expose port 1880 to the
  internet.
- `flows_cred.json` (if it ever exists) is git-ignored on purpose.

## Versioning

Releases are tagged `vMAJOR.MINOR.PATCH`; the history is in
[CHANGELOG.md](CHANGELOG.md).
