# sdk-free-tier-smoke

One-shot GitHub Actions smoke for `@anthropic-ai/claude-agent-sdk` on
standard Linux. Goal: prove the SDK works on a non-Firecracker, non-gVisor
runner so we have data to compare against the Vercel failure in
[`docs/adr/0003-v3-direct-fetch.md`](../../docs/adr/0003-v3-direct-fetch.md).

## Required repo secrets

In the GitHub repo UI: **Settings → Secrets and variables → Actions → New
repository secret**, add:

| Name | Value |
| --- | --- |
| `ANTHROPIC_BASE_URL` | e.g. `https://api.anthropic.com` or your gateway |
| `ANTHROPIC_AUTH_TOKEN` | the bearer token |
| `ANTHROPIC_MODEL` | (optional) e.g. `claude-haiku-4-5` |

## Run

Either push to `main` or trigger manually:

```bash
gh workflow run smoke.yml -f note="manual baseline"
gh run watch
gh run view --log
```

The job summary tab is the cleanest copy target for the ADR.
