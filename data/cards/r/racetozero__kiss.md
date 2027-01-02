# racetozero/kiss

⭐ 26 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/racetozero/kiss) · 个人维护

**给开发者的极简高性能终端编码 Agent 运行壳**

Rust 编写的终端编码 agent harness，灵感来自 Pi。提供 TUI 交互界面与无头（-p）单任务模式，管理会话的持久化、分支、压缩、导入导出；默认提供 read/write/edit/bash 四个工具，支持本地与远程 MCP 服务器（含 OAuth）。内置 45 个 provider 接入与 1,000+ 目录模型，另可添加 OpenAI 兼容 provider；带循环/autoresearch 自动化、决策模型、顾问模型、缓存效率统计，并可通过 Rust/Python/TypeScript/WASM/RPC 嵌入。本地运行、不收集遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 45 个 provider，可选 1,000+ 目录模型，支持自定义 OpenAI 兼容 provider
- 会话管理：resume、branch、compact、import/export
- 循环与 autoresearch 自动化任务，状态保存在 .auto/ 并基于 Git 回滚
- 支持本地与远程 MCP 服务器及多语言 SDK 嵌入

## 适用场景

- 在终端里用自有订阅或 API key 驱动编码 agent 改代码
- 接续 Claude Code、Codex 等其他工具的历史会话
- 用 /loop 反复修复测试或做基准驱动的自动优化
- 通过 SDK/嵌入方式把 agent 能力接入自己的工具链

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: A ridiculously fast terminal coding agent that keeps the interface simple and gives you
> L14: KISS has 45 built-in providers. These include OpenAI Codex (ChatGPT
> L41: - **Private by design.** The KISS harness runs locally and collects no

## 星数曲线

```mermaid
xychart-beta
    title "racetozero/kiss 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-03 23 → 2027-01-02 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c6bc4b2dff88` · [字段定义](../../DATASET.md)*
