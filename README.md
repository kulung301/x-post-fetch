# x-post-fetch

Read an X (Twitter) post's full text, author thread, replies, quotes and articles over plain HTTPS, with no browser, no login and no API key.

This repository packages exactly two components for a Muse home:

- `custom-connectors/custom.x_thread/` — the connector. A pure Python standard library helper (`bin/x_thread.py`) that reads public X posts through the syndication endpoint and the public status page, and assembles a clean digest (or JSON with `--json`).
- `custom-skills/x_post_fetch/` — the companion skill that tells the agent when and how to use the connector.

## Install

Copy the two folders into the matching paths of your Muse home:

```text
custom-connectors/custom.x_thread/  ->  ~/workspace/custom-connectors/custom.x_thread/
custom-skills/x_post_fetch/         ->  ~/workspace/custom-skills/x_post_fetch/
```

There is nothing to connect and no credential to set: `connector.yaml` declares `require_auth: false`. Then call the helper directly:

```text
python3 ~/workspace/custom-connectors/custom.x_thread/bin/x_thread.py "https://x.com/<user>/status/<id>"
```

## Safety notes (read before installing)

- This package was security-audited read-only on 2026-12-02 before adoption (install hooks, lockfile, dependency names, vendored libraries, network monkey-patching, telemetry: all clean; no telemetry at all). Verdict: usable with limits.
- The syndication endpoint is unofficial and undocumented; X can change or retire it without notice. Keep request volume modest, one thread at a time, no bulk crawling or polling.
- The helper ships an opt-in `--direct-network` mode that bypasses the environment proxy and system resolver. Do not enable it unless you understand exactly what it does and your environment allows it; the default mode, which respects the proxy, is the intended path.
- Deleted, protected or age-gated posts cannot be read this way.

## Provenance and license

The code originates from [nyanshiba/muse-tan](https://github.com/nyanshiba/muse-tan) (commit `d933b691d4555c32b594f914236bef70e7cd9c0e`), where it is credited as a Python port of the author's own OpenCode plugin `x-thread` from `nyanshiba/harness-bonsai`. This repository is a selective repackage of only the `custom.x_thread` connector and the `x_post_fetch` skill from that source, so they can be installed on their own. No other part of muse-tan (including its `AGENTS.md`, which is that agent's own operating manual and must never be copied into another Muse home) is included.

MIT — see `LICENSE` (copyright nyanshiba).
