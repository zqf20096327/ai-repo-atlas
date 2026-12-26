# atuinsh/atuin-ai

⭐ 114 · Rust · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/atuinsh/atuin-ai) · 组织维护

**自托管终端优先的 shell AI agent**

由服务端与 shell 客户端组成的终端内 AI agent：用户自托管服务端（提供 Docker 镜像），客户端通过 shell hook（zsh/bash 等）接入，可基于 shell 历史建议命令、重建 Docker 镜像等。配置指向自托管 endpoint，支持 AUTH_TOKEN Bearer 认证。服务端 Apache-2.0、客户端 MIT。Atuin Inc. 不再提供托管服务器，项目处于低维护模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端内 AI agent，通过 shell hook 集成
- 提供 Docker 镜像自托管服务端
- 支持 Bearer Token 认证与 Ollama 后端
- cargo 从源码安装客户端

## 适用场景

- 在终端里让 AI 基于 shell 历史建议命令
- 自托管私人 AI 助手服务
- 让 agent 辅助重建 Docker 镜像等 shell 任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Atuin AI is a self-hosted terminal-first AI agent.
> L28: eval "$(atuin-ai init zsh)"
> L50: The example config reaches Ollama on the Docker host through `host.docker.internal`. On Linux,

## 星数曲线

```mermaid
xychart-beta
    title "atuinsh/atuin-ai 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 101 --> 115
    line [102, 105, 107, 108, 109, 110, 111, 112, 113, 114, 114]
```

2026-12-03 102 → 2026-12-26 114（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `fcf06015431c` · [字段定义](../../DATASET.md)*
