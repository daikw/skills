# x-search CLI source

This directory contains the PEP 723 Python implementation of the xAI x_search CLI.
It uses only the Python standard library (`dependencies = []`), so running it resolves no third-party code. It still needs `uv`, Python 3.12 or newer and, for stored credentials, `dotenvx`.

## Existing installation

Use the already identified `x-search` executable and its installed command help. Credential resolution belongs to that executable; never print tokens or dotenv private keys for diagnosis.

```text
x-search search <query> [-n 1..30] [--language ja] [--from-date YYYY-MM-DD] [--to-date YYYY-MM-DD] [--format markdown|json]
x-search user <@username> [-n 1..30] [--filter <topic>] [--from-date ...] [--to-date ...] [--format ...]
```

JSON output is requested from the model, not guaranteed to be a raw, validated post array. Parse it and verify claimed sources and timestamps.

## Missing installation

Report the missing prerequisite. Installing means placing this reviewed script on PATH and providing credentials, which is a separate approved step. Do not use an unverified remote installer, and do not add dependencies to the script.

## Cost and scope

Select query, dates and result count from the current request. Verify current official pricing when cost changes a decision; old per-query estimates are not current billing evidence.
See [the skill entrypoint](../SKILL.md) for the operation boundary and [xAI documentation](https://docs.x.ai/developers/tools/x-search) for the upstream tool.
