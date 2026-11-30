# StepfenShawn/kota

⭐ 102 · Rust · MIT · 推送 2026-11-08 · [GitHub](https://github.com/StepfenShawn/kota) · [官网](https://crates.io/crates/kota) · 个人维护

**面向开发者的 Rust 可扩展 AI 代码 agent**

以 Rust 编写的轻量、可扩展 AI 代码 agent，可作 CLI 工具使用，也可作为库嵌入自建 agent 项目。配置采用 Lua 文件（受 Neovim 启发），通过 .kota 目录组织 skills、自定义工具、提示模板与 hooks。内置文件读写、代码库扫描、grep 搜索、命令执行、计划管理等工具，提供 code_review、refactor、debug、documentation 四个内置技能。模型接入限定为任意 OpenAI 兼容的 /chat/completions 端点，通过 api_base 指定。安装依赖 Rust 的 cargo，版本 0.1.4。MCP 支持目前标注为规划中的功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lua 配置与 .kota 目录组织 skills/工具/提示/hooks
- 可作 CLI 也可作为 Rust 库（AgentBuilder/ContextManager）构建自定义 agent
- 连接任意 OpenAI 兼容 /chat/completions 端点
- 内置 code_review/refactor/debug/documentation 四个技能与文件、搜索、执行类工具

## 适用场景

- 在终端里让 AI 执行代码审查、重构、调试、写文档
- 用 Rust 库形式构建自己的 AI 代码 agent
- 通过自定义命令和技能适配个人开发工作流

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A lightweight, highly extensible ai code agent, built in Rust:
> L110: Kota talks to any **OpenAI-compatible** `/chat/completions` endpoint!

## 星数曲线

```mermaid
xychart-beta
    title "StepfenShawn/kota 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-30"]
    y-axis "stars" 99 --> 103
    line [100, 101, 100, 101, 102, 102]
```

2026-10-28 100 → 2026-11-30 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `bdb654a0ffaf` · [字段定义](../../DATASET.md)*
