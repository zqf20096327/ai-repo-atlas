# ANDRETRIPOL/OpenGhost

⭐ 624 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ANDRETRIPOL/OpenGhost) · [官网](https://openghost.tech/) · 个人维护

**三平台桌面 AI agent：执行任务并配可视化图示**

OpenGhost 是面向 Windows/macOS/Linux 的桌面 agent 应用，可运行命令、编辑文件、操作 git，并在自带浏览器面板中代用户访问网页。核心机制为自研 agent 循环与工具集、43 种可编辑绘图引擎、计划步骤与完成校验、多会话记忆与滚动摘要、定时 routines、Agent Skills 格式支持。依赖 Anthropic 官方 SDK 与 Claude 服务，本地运行 Granite 嵌入模型做语义聊天搜索，内置 TinyASR 离线语音输入。代码仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 agent 引擎：命令、文件、git、网页、PDF、视频帧等工具与三种权限模式
- 43 种可现场编辑的绘图引擎，回答旁生成图表与示意图
- 自带浏览器面板，agent 在用户已登录的账号内操作页面
- 本地 Granite 嵌入模型语义搜索与 9 语言离线语音输入

## 适用场景

- 让 agent 代我完成网页查询、文件整理等任务
- 学习概念时让回答附带图表与流程图
- 在浏览器里用我自己的账号执行多步骤操作
- 设置每日检查、价格提醒等定时任务

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: OpenGhost is a desktop agent for Windows, macOS and Linux. It runs commands, edits files, keeps git and works on th
> L40: - **The agent.** The loop, the tools (commands, files, git, web search, pages, PDFs, video frames), the approval ca
> L46: The app stands on three things only: Electron, which gives it a window, Anthropic's official SDK, which talks to Cl

## 星数曲线

```mermaid
xychart-beta
    title "ANDRETRIPOL/OpenGhost 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 276 --> 653
    line [307, 315, 319, 325, 331, 405, 443, 477, 516, 533, 558, 565, 568, 588, 593, 595, 604, 607, 610, 609, 615, 618, 621, 622, 622]
```

2026-12-04 307 → 2027-01-02 622（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f8584e12f7e9` · [字段定义](../../DATASET.md)*
