# gszr/lunar

⭐ 21 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/gszr/lunar) · 个人维护

**面向开发者的可自定义 Lua 配置编码 agent CLI**

Lunar 是一个用 Rust 编写的编码 harness（CLI 工具）：宿主程序负责终端、模型传输与四个工具（读、编辑、bash、确认），Lua 侧负责模型与 provider 配置。刻意保持小巧，不强制计划模式、子 agent、审批提示等流程。支持通过订阅或自带 API key 接入 provider，会话中用 /model、/context、/config 等命令切换模型、查看 token 用量与检查请求。目前仅支持 macOS 和 Linux，声明为早期软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 宿主 + Lua 配置的分层架构，提供 provider/model 配置
- 会话中通过 /model、/config 等命令切换模型与 provider，无需重启
- /request、/context、/debug 等命令可查看请求内容、token 分布与响应头
- 通过 brew 或 cargo 安装

## 适用场景

- 在终端中用自有 API key 或订阅运行编码 agent
- 会话中在多个模型与 provider 之间切换
- 查看每次请求的上下文与 token 占用情况

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Lunar is deliberately small: a Rust host owns the terminal, model transport, and
> L22: - Want to use your xAI, OpenAI, or Anthropic[^anthropic-policy] subscriptions? No problem, Lunar
> L63: Lunar is early software for macOS and Linux.

## 星数曲线

```mermaid
xychart-beta
    title "gszr/lunar 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-23 21 → 2026-12-22 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c97630920a37` · [字段定义](../../DATASET.md)*
