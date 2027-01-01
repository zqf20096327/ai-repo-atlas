# ANDRETRIPOL/OpenGhost

⭐ 622 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ANDRETRIPOL/OpenGhost) · [官网](https://openghost.tech/) · 组织维护

**面向桌面用户的开源 AI Agent，可执行任务并可视化解释**

OpenGhost 是运行于 Windows、macOS 和 Linux 的开源桌面 AI Agent（Electron 应用），可运行命令、编辑文件、操作 git，并通过自带的浏览器面板访问网页与用户已登录的账户。核心机制包括：可视化绘图引擎（40 余种图形随回答生成并可就地编辑）、多步骤计划与完成校验、例程与提醒、分层记忆与对话压缩、语义聊天搜索（本地 Granite Embedding 模型）、Agent Skills 格式支持。安装方式为各平台安装包，另提供网页试用版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自带 Agent 引擎、浏览器工具与绘图引擎，无 UI 框架/图表库/Agent 框架等第三方组装件
- 回答伴随 43 种可交互、可就地编辑的图形（流程图、曲线等）
- Agent 可操作用户已登录账户的内置浏览器，含自定义 MCP server
- 本地语义搜索：Granite Embedding 97M 模型下载 124MB 后完全在本机运行

## 适用场景

- 让 Agent 代为执行文件、命令、git 与网页上的多步骤任务
- 通过带图表/示意图的回答理解数据库索引、物理曲线等概念
- 设置每日检查、定时提醒等后台例程
- 在本地对全部聊天记录按内容或语义检索

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L30: OpenGhost is an open desktop agent for Windows, macOS and Linux. It runs commands, edits files, keeps git and works
> L40: - **The agent.** The loop, the tools (commands, files, git, web search, pages, PDFs, video frames), the approval ca
> L46: The app stands on three things only: Electron, which gives it a window, Anthropic's official SDK, which talks to Cl

## 星数曲线

```mermaid
xychart-beta
    title "ANDRETRIPOL/OpenGhost 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 274 --> 653
    line [305, 307, 315, 319, 325, 331, 405, 443, 477, 516, 533, 558, 565, 568, 588, 593, 595, 604, 607, 610, 609, 615, 618, 621, 622]
```

2026-12-03 305 → 2027-01-01 622（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e4e00bdadd8f` · [字段定义](../../DATASET.md)*
