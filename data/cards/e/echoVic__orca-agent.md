# echoVic/orca-agent

⭐ 520 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/echoVic/orca-agent) · [官网](https://orcaagent.dev/) · 个人维护 · 中文 README

**面向终端的 DeepSeek 原生编码 agent**

以 Rust 编写、本地运行的终端编码 agent：读取代码、编辑文件、运行 shell 命令并验证结果，提供交互式 TUI 与适用于脚本/CI 的 `orca exec` 两种使用方式。直接使用 DeepSeek 的推理与工具调用语义（SSE 流式输出、上下文管理、重试）。机制包括四级审批模式（suggest/auto-edit/full-auto/plan）、按文件夹信任、MCP 服务器接入、子代理与工作流、会话恢复/分叉/回滚检查点，以及 macOS 14+ 上的 computer use。通过 npm 包或原生二进制安装，MIT 许可，支持 macOS/Linux/Windows 的 ARM64 与 x64。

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

- 直接使用 DeepSeek 推理与工具调用语义，SSE 流式输出
- 四级审批模式与受限沙箱，按文件夹信任机制
- 支持 MCP 服务器、子代理与工作流的持久执行范围
- 文件检查点回滚、会话恢复/分叉，`orca exec` 支持 CI

## 适用场景

- 在终端里让 agent 完成读取、编辑、运行并验证的编码任务
- 在 CI 或脚本中通过 `orca exec` 无头运行编码任务
- 接入 MCP 服务器扩展 agent 工具能力
- macOS 上让 agent 检查与操作其他应用界面

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Orca Agent is a DeepSeek-native coding agent for your terminal.
> L178: - Uses DeepSeek's reasoning and tool-use semantics directly, with SSE streaming,
> L193: - Gates risky actions with `suggest`, sandboxed `auto-edit`, full-access

## 星数曲线

```mermaid
xychart-beta
    title "echoVic/orca-agent 星数(近 11 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03"]
    y-axis "stars" 508 --> 522
    line [512, 513, 509, 513, 516, 518, 519, 520, 521, 520, 520]
```

2026-10-31 512 → 2026-12-03 520（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ffbd6803f84a` · [字段定义](../../DATASET.md)*
