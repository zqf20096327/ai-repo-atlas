# scarletdonorhovel/kiri-agent-extended

⭐ 41 · 推送 2026-12-04 · [GitHub](https://github.com/scarletdonorhovel/kiri-agent-extended) · 组织维护

**面向开发者的 Rust 编码 Agent CLI 社区分叉，扩展多模型接入**

libracoder/kiri 的社区扩展分叉：在保留上游单 Rust 二进制、流式 TUI、sub-second 启动与 agent loop 的基础上，新增 GLM、DeepSeek、Kimi、Qwen 的原生支持，提供 SQLite/内存/兼容 OpenAI 端点的可插拔长期记忆后端、一等 MCP 客户端，以及按会话统计 token 与费用的账本并支持硬预算截断。分叉政策为 main 跟随上游，新增功能置于 feature flags 之后。面向 Windows 用户提供签名安装器与便携 zip，上游则聚焦 macOS/Linux。README 声明为非官方分叉，与上游作者无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GLM、DeepSeek、Kimi、Qwen 原生接入，另有 OpenAI、Anthropic 与本地推理
- 可插拔长期记忆后端（SQLite、内存、OpenAI 兼容检索端点）
- 一等 MCP 客户端，脚本与 TUI 行为一致
- 按会话的 token/费用账本与硬预算截断

## 适用场景

- 在 Windows 终端中使用便携版编码 Agent
- 用 GLM/DeepSeek/Qwen 等国产模型驱动 CLI 编码工作流
- 通过 MCP 在脚本与 TUI 中统一接入自有工具与资源
- 按会话控制 token 预算与成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Extended community fork of libracoder/kiri** — the fastest-growing new open-source AI agent of the season (15k+ st
> L9: - 🔌 **Broader provider matrix** — GLM, DeepSeek, Kimi and Qwen native support alongside OpenAI, Anthropic and local 
> L17: The upstream core: a single Rust binary, sub-second startup, streaming TUI, and an agent loop designed to be read i

## 星数曲线

```mermaid
xychart-beta
    title "scarletdonorhovel/kiri-agent-extended 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 226
    line [210, 208, 206, 199, 198, 155, 154, 43, 42, 41, 41]
```

2026-12-05 210 → 2027-01-02 41（-169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f8c92f5e77e6` · [字段定义](../../DATASET.md)*
