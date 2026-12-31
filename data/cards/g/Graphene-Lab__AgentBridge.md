# Graphene-Lab/AgentBridge

⭐ 27 · C# · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Graphene-Lab/AgentBridge) · [官网](https://graphenelab.it/AgentBridge/) · 组织维护

**面向办公场景的本地自主 AI 助手，以 MCP 服务器形式提供**

自托管服务器，在单进程中运行自有 agent 引擎（AIOrchestrator/AgentHarness），提供全屏终端聊天界面与 OpenAI 协议兼容的 HTTP API 两类接口；能力以编译后的 .NET 程序集插件形式从 Tools/ 目录加载，覆盖 Word/Excel/PPT/PDF、播客、CAD、ERP 等域。内置文件版本化回滚、行为边界护栏，不提供代码执行功能；Linux 提供 Flatpak 桌面应用，下载包自包含、无需安装 .NET。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单进程同时服务终端 TUI 与 OpenAI 协议 API（POST /v1/chat/completions）
- 工具为编译 .NET 程序集插件，启动时扫描 Tools/ 目录热加载
- 文件操作可通过版本化回滚，agent 行为受结构性沙盒约束
- 提供 16-bit 像素办公室可视化界面 OfficeManager 展示 agent 状态

## 适用场景

- 让 AI 助手在本机处理邮件、文档等办公任务
- 通过 OpenAI 兼容 API 让脚本和机器人调用同一组 agent
- 无技术背景员工在护栏约束下使用办公自动化

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: AgentBridge is a self-hosted server that runs its own AI agents behind two primary interfaces in a single process: a
> L13: It is the first **agentic** **harness** system for next-generation artificial intelligence that introduces signific
> L145: AgentBridge is published for Linux as a **Flatpak desktop application** — the engine plus

## 星数曲线

```mermaid
xychart-beta
    title "Graphene-Lab/AgentBridge 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 19 --> 28
    line [20, 22, 23, 24, 25, 26, 27, 27]
```

2026-12-02 20 → 2026-12-31 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `64479f1c263c` · [字段定义](../../DATASET.md)*
