<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="License Sync · HuberyYang Studio">
</picture>
</h1>

<p align="center">Inspect how GitHub Actions copies a license file to a fixed list of repositories.</p>

<p align="center"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>　　<strong><a href=".github/workflows/repo-sync.yml">Workflow</a></strong> · <a href="LICENSE">Source</a> · <a href="#review-a-run">Checks</a></p>

<p align="center"><a href="./LICENSE"><img alt="Source · LICENSE" src="https://img.shields.io/badge/Source-LICENSE-485366?style=flat"></a> <a href=".github/workflows/repo-sync.yml"><img alt="Target · main" src="https://img.shields.io/badge/Target-main-485366?style=flat"></a> <a href=".github/workflows/repo-sync.yml"><img alt="GitHub · Actions" src="https://img.shields.io/badge/GitHub-Actions-485366?style=flat"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/License-MIT-c89627?style=flat"></a></p>

## Check the destination first

> A run can push directly to `main` in other repositories. Inspect the target list in the [workflow](.github/workflows/repo-sync.yml) before considering a run.

This repository holds the [source LICENSE](LICENSE). The workflow uses the explicit `matrix.repo` list. Adding a topic such as `sync-enabled` to a repository does not enroll it automatically.

## What triggers a run

| Event | Effect |
| --- | --- |
| A push to `main` changes `LICENSE` | Starts synchronization |
| Manual dispatch | Starts synchronization even without a license change |
| Only `README.md` changes | Does not match the push path filter |

Each job checks out the source and one destination, copies the license and stages `LICENSE`. When the staged content differs, the job commits the change and pushes it to the destination’s `main`. The target may run its own workflows after that push.

## Review a run

1. Match the source revision to the intended license. Verify the current owner, repository name and licensing decision for every destination. Treat old organization names and retired projects as unresolved until checked.
2. Review the [run history](https://github.com/HuberyYang-Studio/workflows/actions/workflows/repo-sync.yml) per destination. One failure does not cancel the other jobs. A skipped commit may mean the files already match.
3. Check the actual target diff and downstream runs before retrying. If a destination needs a correction, review a targeted revert with its maintainer. Never paste credentials into a public issue.

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) · [Hubery Yang](https://github.com/Hub-yang)
