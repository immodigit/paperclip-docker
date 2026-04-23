# Paperclip Docker Image

Automated Docker image build for [paperclipai/paperclip](https://github.com/paperclipai/paperclip).

## Image

```
ghcr.io/immodigit/paperclip:latest
```

## Build Schedule

- **Weekly** on Mondays at 04:00 UTC from upstream `master`
- **Manual** via workflow dispatch (custom branch/tag/SHA supported)

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Most recent build from upstream `master` |
| `<short-sha>` | Pinned to a specific upstream commit |
| `YYYYMMDD` | Date-based tag for tracking build freshness |

## Security

Each build is scanned with [Trivy](https://github.com/aquasecurity/trivy) for critical and high vulnerabilities.

## OCI Labels

Images include standard [OCI annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md) for source tracking, licensing, and build provenance.
