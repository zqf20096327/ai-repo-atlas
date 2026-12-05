# echoVic/orca-agent

⭐ 521 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/echoVic/orca-agent) · [官网](https://orcaagent.dev/) · 组织维护 · 中文 README

**面向终端的 DeepSeek 原生编码 Agent：读码改文件跑命令到任务完成**

以 Rust 编写、本地运行的终端编码 Agent：接收任务后读取代码、编辑文件、运行命令并验证结果。提供交互式 TUI 与 `orca exec` 脚本/CI 两种使用方式。直接使用 DeepSeek 的推理与工具调用语义，支持 SSE 流式、自动上下文管理与重试。包含多级审批模式（suggest/auto-edit/full-auto/plan）、文件检查点回滚、子代理、MCP 服务器接入、macOS 计算机操作，以及 1 分钟至 7 天的一次性提醒功能。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接使用 DeepSeek 推理与工具调用语义，SSE 流式与自动上下文管理
- 四级审批模式（suggest/auto-edit/full-auto/plan）与工具调用审批面板
- 基于内容寻址检查点的 /rewind 文件回滚（保留最近 100 个 pre-image）
- MCP 服务器接入、文件定义子代理与后台任务 dock

## 适用场景

- 在终端里交给 AI Agent 一个编码任务并持续跟踪其执行
- 在 CI 脚本中通过 orca exec 无头运行编码任务
- 接入自有 MCP 工具扩展 Agent 能力
-  macOS 上让 Agent 操作图形界面应用完成无 CLI 的工作

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Orca Agent is a DeepSeek-native coding agent for your terminal.
> L213: - Uses DeepSeek's reasoning and tool-use semantics directly, with SSE streaming,

## 星数曲线

```mermaid
xychart-beta
    title "echoVic/orca-agent 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-05"]
    y-axis "stars" 508 --> 522
    line [513, 509, 513, 516, 518, 519, 520, 521, 520, 521]
```

2026-11-02 513 → 2026-12-05 521（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3c6942123019` · [字段定义](../../DATASET.md)*
