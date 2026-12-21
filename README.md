# missionkit MCP server

An MCP server for the NASA Science Cloud that searches and reads curated **public NASA mission documentation**: manuals,
handbooks, release notes, status pages and papers. It returns the documents' own passages, each with a citation (title,
address, date, version). No language model writes the results.

This repository describes the server for the [Science Cloud Registry](https://registry.sciencecloud.nasa.gov). The source code is
maintained privately; the server is distributed as a container image.

## Missions

Each deployment serves **one** mission, chosen with the `MK_MCP_MISSION` environment variable:

| `MK_MCP_MISSION` | Documentation |
|---|---|
| `chandra` | Chandra X-ray Observatory |
| `fermi` | Fermi Gamma-ray Space Telescope |
| `heasarc` | HEASARC high-energy astrophysics analysis software and data |
| `hst` | Hubble Space Telescope |
| `pandora` | Pandora SmallSat |
| `roman` | Nancy Grace Roman Space Telescope |
| `swift` | Neil Gehrels Swift Observatory |

Without `MK_MCP_MISSION`, the server does not start.

## Tools

All tools are read-only.

| Tool | What it does |
|---|---|
| `mission_info` | the mission, and what its index holds: document counts, document types, index date, newest publication date |
| `search_docs` | the best passages for a query, with citations and hints about what the passages do not cover |
| `read_document` | one whole document, a page at a time, with its outline |
| `get_passage` | one passage in full, optionally with the passages around it |

## Deploying on the Science Cloud

- **Image:** `ghcr.io/brianppowell/missionkit-mcp:<version>`, for example `0.1.20261211`. The last part of the version is the date of the newest index.
- **Transport:** Streamable HTTP on port 8080, path `/mcp`. Health check: `GET /healthz`.
- **Environment:** `MK_MCP_MISSION` is required.
- **Resources:** 2 GB of memory and 1 to 2 CPUs.
- **Needs:** no API key, no outbound network access and no writable disk.

The server has no sign-in of its own: reach it through the Science Cloud Agent Gateway (`https://ag.sciencecloud.nasa.gov/mcp`),
which authenticates callers.

## Content

Every document in the indexes comes from public sources: mission and archive websites, public reports and published papers.
The indexes are rebuilt from those sources; each image version carries the date of its newest index.
