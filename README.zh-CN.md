<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="License Sync · HuberyYang Studio">
</picture>
</h1>

<p align="center">查看 GitHub Actions 如何把许可文件同步到指定仓库。</p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong>　　<strong><a href=".github/workflows/repo-sync.yml">工作流</a></strong> · <a href="LICENSE">源文件</a> · <a href="#核查一次运行">核查</a></p>

<p align="center"><a href="./LICENSE"><img alt="Source · LICENSE" src="https://img.shields.io/badge/Source-LICENSE-485366?style=flat"></a> <a href=".github/workflows/repo-sync.yml"><img alt="Target · main" src="https://img.shields.io/badge/Target-main-485366?style=flat"></a> <a href=".github/workflows/repo-sync.yml"><img alt="GitHub · Actions" src="https://img.shields.io/badge/GitHub-Actions-485366?style=flat"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/License-MIT-c89627?style=flat"></a></p>

## 先核对目标仓库

> 一次运行可能直接向其他仓库的 `main` 推送提交。请先核对[工作流](.github/workflows/repo-sync.yml)中的目标清单。

本仓库的 [LICENSE](LICENSE) 是同步源。目标由 `matrix.repo` 逐项列出。单独给仓库加上 `sync-enabled` 标签不会把它加入同步。

## 哪些操作会触发同步

| 事件 | 影响 |
| --- | --- |
| 推送到 `main` 且改动 `LICENSE` | 触发同步 |
| 手动触发 | 即使许可文件未改也可以启动 |
| 只修改 `README.md` | 不符合推送路径条件 |

每个任务分别检出源仓和一个目标仓，复制并暂存 `LICENSE`。暂存内容有差异才会提交，随后推送到目标仓的 `main`。这次推送还可能触发目标仓自己的工作流。

## 核查一次运行

1. 对照源提交核实许可文件。逐项确认目标所有者、仓库名称和许可决定。遇到旧组织名或退役工程时，先停下来核实。
2. 在[运行记录](https://github.com/HuberyYang-Studio/workflows/actions/workflows/repo-sync.yml)中逐仓查看。单个任务失败不会取消其他任务。没有提交也可能是文件已经一致。
3. 重试前核对目标仓的实际差异与后续任务。需要纠正时，和对应维护者核对单仓回退范围。公开反馈中不要粘贴凭据。

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) · [Hubery Yang](https://github.com/Hub-yang)
