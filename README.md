# silence-audit

> The silences that quietly turned into permanent blindfolds.

**Status:** 🚧 In development

## Overview

Report Alertmanager silences that never expire, silences covering more than their comment claims, and the ones nobody has reviewed since they were created.

## Features

- Finds silences with no real end date, or an end date that has been extended over and over
- Expands each silence's matchers against live alerts and lists everything it actually suppresses, not just what the comment mentions
- Flags over-broad matchers — a bare `severity` or a regex that swallows a whole namespace
- Sorts by age and by creator, exposing the ones nobody has looked at since the incident that created them
- Reports silences that suppress alerts which have never fired, and silences matching nothing at all
- Table, JSON and Markdown output, with a non-zero exit for CI so a review can be enforced on a schedule

## Stack

Go + the prometheus/alertmanager API v2 client, the prometheus/prometheus label matcher parser, prometheus/client_golang for querying alert history, cobra for the CLI.

## Usage

```bash
silence-audit --alertmanager http://localhost:9093 --max-age 30d --flag-never-expiring --format table
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [prom-alert-lint](https://github.com/moveeeax/prom-alert-lint/issues/2).
