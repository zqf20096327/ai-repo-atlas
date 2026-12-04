# AntigmaLabs/ante

⭐ 2,058 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/AntigmaLabs/ante) · [官网](https://ante.run) · 组织维护

**终端内自包含的编码 agent，支持本地离线模型运行**

由 Antigma Labs 开发的终端编码 agent，以单个约 15MB 的 Rust 可执行文件分发，无运行时外部依赖。提供交互 TUI、headless（`ante -p`）、server（stdio/socket）与 gateway（Slack/Discord）四种运行模式；内置本地推理引擎管理（模型发现、内存估算、离线运行），本地模型与托管 provider 共用同一提示与工具栈。通过 `--profile` 切换设置文件可替换系统提示词与工具集；`/term` 可编排 tmux 中的其他 agent 会话。`/term` 编排需 tmux；Windows 需 WSL。仓库另含 ACP 服务器、Rust SDK 与示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制零运行时依赖，支持 macOS/Linux（Windows 经 WSL）
- 内置本地推理：离线运行 gguf 模型，无需 API key 与网络
- settings profile 声明式定义 agent，含替换系统提示词
- /term 编排 tmux 中的 Claude Code/Codex 等其他 agent 会话

## 适用场景

- 在终端里让 agent 修 bug、写测试等编码任务
- 无网络或无 API key 环境下用本地模型跑 agent
- 用同一二进制按 profile 定制不同用途的助手
- 让主 agent 协调并驱动多个其他 agent CLI

## 场景标签

`编码 Agent` `推理引擎` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A ghost in your shell.** Ante is a self-contained coding agent that lives in your terminal and self-organizes. One
> L45: Local models are a first-class way to run Ante. They sit in the same catalog as hosted providers and run the same f
> L74: ## Orchestrate agents with `/term`

## 星数曲线

```mermaid
xychart-beta
    title "AntigmaLabs/ante 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 2050 --> 2059
    line [2051, 2052, 2053, 2055, 2057, 2058]
```

2026-11-26 2,051 → 2026-12-04 2,058（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7a31a7a28fa1` · [字段定义](../../DATASET.md)*
