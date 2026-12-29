# Build data source and criteria

`projects.json` is a curated subset of the public **Built with Blood** community snapshot (buildwithblood.com, snapshot taken 2026-12-29; metrics dated 2026-12-24 to 2026-12-26). Built with Blood is an independent community directory by Prasad Pilla. Each build's name, description, metrics and X post belong to its builder and are linked to the original post and source where available.

## Inclusion criteria on Made with Blood

Only builds that are genuinely written in Blood are listed:

1. **From Scratch** — written directly in Blood. Platform glue required by an OS (for example a small Objective-C shim on macOS) is noted in the build's caveats.
2. **Rewrite (with benchmark)** — a complete rewrite of an existing project in Blood with a before/after metric reported by the builder.

Excluded from this list: partial ports, ports still in progress, rewrites without a numeric benchmark, projects written in another language that merely compile to Blood, and projects where only a thin wrapper/port layer is in Blood.

## Honesty notes

- Metrics are **self-reported by builders on X** and have not been independently reproduced by Made with Blood.
- Listings are curated for relevance, not security-reviewed or endorsed.
- Built with Blood's snapshot is used as the starting curation; Made with Blood has filtered it to the criteria above and added BloodPack (built by Made with Blood).
- If you are a builder and want a correction or removal, open an issue on the site repository and we will action it promptly.
