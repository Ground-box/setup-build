<p align="center">
  <a href="https://groundbox.dev?utm_source=github&utm_medium=readme&utm_campaign=setup-build">
    <img alt="Groundbox" src="https://groundbox.dev/brand/mark.svg" width="64" height="64">
  </a>
</p>

<h1 align="center">Groundbox setup-build</h1>

<p align="center">
  Faster Docker builds in GitHub Actions. Your layer cache stays between builds,<br>
  so a rebuild only redoes the layers that changed. <code>docker/build-push-action</code> works unchanged.
</p>

<p align="center">
  <a href="https://github.com/Ground-box/setup-build/tags"><img alt="Version" src="https://img.shields.io/github/v/tag/Ground-box/setup-build?color=e27d4e&label=version"></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-d2cdc6"></a>
  <img alt="Any runner" src="https://img.shields.io/badge/runners-any%20with%20Docker-23211f">
</p>

<p align="center">
  <a href="https://groundbox.dev/docs/builds?utm_source=github&utm_medium=readme&utm_campaign=setup-build">Docs</a> ·
  <a href="https://app.groundbox.dev/signup?utm_source=github&utm_medium=readme&utm_campaign=setup-build">Get a free account</a> ·
  <a href="https://groundbox.dev?utm_source=github&utm_medium=readme&utm_campaign=setup-build">groundbox.dev</a>
</p>

---

## Quick start

Add one step before your build:

```yaml
- uses: Ground-box/setup-build@v1
  with:
    api-key: ${{ secrets.GROUNDBOX_API_KEY }}
- uses: docker/build-push-action@v6
  with:
    push: true
    tags: ghcr.io/acme/app:latest
```

Get an API key with `builds:write` from the Keys page in the [Groundbox dashboard](https://app.groundbox.dev/keys?utm_source=github&utm_medium=readme&utm_campaign=setup-build), and save it as the `GROUNDBOX_API_KEY` secret. Remote builds work on every plan.

## What you get

- **A warm cache on every build.** The cache is kept per project between builds, so the second build of a Dockerfile reuses every layer that did not change. No `cache-from` or `cache-to` to set up.
- **A bigger builder.** BuildKit on a Groundbox builder with 8 vCPUs and 16 GB, whatever runner the job is on.
- **Nothing else changes.** `docker/build-push-action`, your Dockerfile and your tags stay as they are.
- **Private by default.** The builder is not on the internet. Teams never share a cache.

## Inputs and outputs

| Input | Default | What it does |
|---|---|---|
| `api-key` | (required) | A Groundbox API key with `builds:write`. Keep it in a secret. |
| `project` | the repository | Names the layer cache. Builds of one project share it. |
| `use` | `true` | Makes the builder the default for later steps. |

| Output | What it is |
|---|---|
| `name` | The buildx builder's name, for `builder:` on build-push-action. |

## How it works

Works on any runner with Docker and buildx: Groundbox runners, GitHub-hosted runners, your own. The step starts the builder (up to a minute when it was stopped), then runs a small proxy for the rest of the job: buildx's remote driver talks to a local socket, and each connection goes to the builder over the Groundbox API (HTTPS WebSocket).

The result of a build stays in the builder's cache unless you push it (`push: true`) or load it (`load: true`, which sends the image back to the runner).

Images are built natively for `linux/amd64`. `linux/arm64` builds run under QEMU emulation: they work, slowly.

`dist/proxy.mjs` is a bundle of the Groundbox CLI's build proxy and `ws`, built from the Groundbox repository.

## Price

Builder time is billed like CI time at the 8 vCPU runner's price, $0.013 a minute, by the second, from the builder's start to its stop. The cache is included. [Pricing](https://groundbox.dev/pricing?utm_source=github&utm_medium=readme&utm_campaign=setup-build)

## Why Groundbox

- **CI runners at 70% less than GitHub runners.** Change one `runs-on` line. Billed by the second.
- **About twice as fast.** On 10 open-source projects, 2 vCPU against 2 vCPU, the median job ran 2.4× faster with a warm cache. [Method and raw timings](https://github.com/Ground-box/benchmarks).
- **Caches next to your jobs.** On Groundbox runners, Actions caches, package mirrors and Docker layers sit on the same box as each Linux job.
- **Start free.** 3,000 CI minutes a month and $5 of usage, no card.

## More from Groundbox

| | |
|---|---|
| [skills](https://github.com/Ground-box/skills) | `ci-tuneup`: an agent skill that makes your GitHub Actions faster and cheaper |
| [groundbox-integrations](https://github.com/Ground-box/groundbox-integrations) | Groundbox sandboxes for OpenCode, Mastra, Pydantic AI, the OpenAI Agents SDK and more |
| [benchmarks](https://github.com/Ground-box/benchmarks) | The CI runner benchmark: workflows, harness and every raw result |

## License

MIT
