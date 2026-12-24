# ansumanshah/noodle

⭐ 3 · Swift · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ansumanshah/noodle) · [官网](https://getnoodle.dev) · 个人维护 · 中文 README

**给 Mac 开发者的容器运行与本地模型管理一体化应用**

面向 Apple silicon Mac 的原生应用，在同一界面提供 Docker 兼容容器引擎、本地 GGUF/MLX 模型运行和 GitHub Actions 自托管 runner。容器部分通过 Virtualization.framework 的单个 Linux VM 与自研 Docker Engine API 实现，配合现有 docker CLI、Compose 与 buildx 使用；模型部分经由 mlx-serve 提供 OpenAI/Anthropic 兼容端点；Agent 组件在一次性容器中运行 headless Claude Code 并限制出网与支出。要求 macOS 26+，当前为 beta，尚未经独立安全评审，不可作不可信代码沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Docker 兼容引擎，空闲时约 7 MB、零唤醒，配合现有 docker CLI/Compose/buildx
- GGUF 与 MLX 模型经 OpenAI/Anthropic 兼容端点提供，支持多模态输入与外部硬盘存储
- Noodle Agent 在一次性容器中运行 headless Claude Code，限制出网并设支出上限
- 临时性 GitHub Actions 自托管 runner，可在 Linux 容器或 macOS 中运行

## 适用场景

- 在 Mac 上替代常驻容器引擎进行开发与构建
- 本地运行 GGUF/MLX 模型并接入兼容 API 端点
- 用自家 Mac 作为 GitHub Actions 自托管 runner
- 在隔离容器中安全地跑 coding agent 任务

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Docker-compatible containers, local AI models and GitHub Actions runners on Apple silicon, in one small native Mac a
> L49: - **Noodle Models:** GGUF and MLX models served through one pinned mlx-serve process on an OpenAI and Anthropic com
> L50: - **Noodle Agent** (command line): runs headless Claude Code on a copy of a folder in a throwaway container, with e

## 星数曲线

```mermaid
xychart-beta
    title "ansumanshah/noodle 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6347eb96ba15` · [字段定义](../../DATASET.md)*
