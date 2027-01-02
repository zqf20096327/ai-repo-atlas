# echoVic/risso

⭐ 494 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/echoVic/risso) · [官网](https://rissoagent.dev/) · 组织维护

**面向终端开发者的 DeepSeek 原生终端编码 Agent**

Risso Agent 是运行于终端的 DeepSeek 原生编码 Agent：接收任务后读取代码、编辑文件、执行命令并验证结果，直至任务完成或需人工介入。提供 TUI 交互界面与 `risso exec` 无头模式（可接入脚本与 CI）。用 Rust 编写、本地运行、MIT 许可。首次运行需信任工作区并配置 DeepSeek API key。支持 MCP 服务器接入、文件定义的 subagent、后台任务、计划/目标/会话管理；macOS 14+ 提供计算机操作（computer use）能力，可检查和操作其他应用。工具调用带分级审批模式（suggest/auto-edit/full-auto/plan）。由原项目 Orca 迁移而来，提供自动迁移与兼容别名机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 与 `risso exec` 双形态：交互式工作或接入脚本/CI
- MCP 服务器后台连接，MCP prompt 映射为斜杠命令
- 四级审批模式（suggest→auto-edit→full-auto→plan）与按调用/会话/永久授权规则
- macOS 14+ computer use：检查并操作其他应用，带应用级授权

## 适用场景

- 在终端里给 AI 下达编码任务并逐步审批其文件编辑与命令执行
- 在 CI 脚本中通过 `risso exec` 以无头模式运行编码任务
- 通过 MCP 接入自有工具服务器扩展 Agent 能力
- 从原 Orca 安装迁移配置、凭据与会话历史

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Risso Agent is a DeepSeek-native coding agent for your terminal.
> L18: for interactive work or `risso exec` for scripts and CI. Risso is built in Rust,

## 星数曲线

```mermaid
xychart-beta
    title "echoVic/risso 星数(近 8 点)"
    x-axis ["2026-12-06", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 488 --> 524
    line [521, 491, 492, 493, 492, 493, 494, 494]
```

2026-12-06 521 → 2027-01-02 494（-27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f413b9b32ada` · [字段定义](../../DATASET.md)*
