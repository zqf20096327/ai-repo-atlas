# echoVic/orca-agent

⭐ 520 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/echoVic/orca-agent) · [官网](https://orcaagent.dev/) · 组织维护 · 中文 README

**面向开发者的 DeepSeek 原生终端编码 Agent**

以 Rust 编写、本地运行的终端编码 Agent：接收任务后读取代码、编辑文件、运行命令并验证结果，直到任务完成或需要用户介入。提供交互式 TUI 与面向脚本/CI 的 `orca exec` 两种形态。机制上直接使用 DeepSeek 的推理与工具调用语义、SSE 流式输出、MCP 服务器接入、子代理与工作流、多级审批模式（suggest/auto-edit/full-auto/plan）与文件检查点回滚。MIT 许可，通过 npm 或安装脚本分发，支持 macOS/Linux/Windows 的 ARM64 与 x64。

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

- 直接使用 DeepSeek 推理与工具调用语义，SSE 流式输出与自动上下文管理
- 多级执行模式与按文件夹信任机制控制风险操作
- MCP 服务器接入与文件定义的子代理、工作流
- 编辑前保存文件检查点，支持会话回滚与 fork

## 适用场景

- 在终端里给 Agent 派发编码任务并自动完成编辑与验证
- 在 CI 或脚本中通过 orca exec 无人值守执行任务
- 接入 MCP 服务器扩展 Agent 工具能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Orca Agent is a DeepSeek-native coding agent for your terminal.
> L210: - Uses DeepSeek's reasoning and tool-use semantics directly, with SSE streaming,

## 星数曲线

```mermaid
xychart-beta
    title "echoVic/orca-agent 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-04"]
    y-axis "stars" 508 --> 522
    line [513, 509, 513, 516, 518, 519, 520, 521, 520, 520]
```

2026-11-01 513 → 2026-12-04 520（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cca436d14018` · [字段定义](../../DATASET.md)*
