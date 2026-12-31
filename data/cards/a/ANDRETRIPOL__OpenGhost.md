# ANDRETRIPOL/OpenGhost

⭐ 621 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ANDRETRIPOL/OpenGhost) · [官网](https://openghost.tech/) · 个人维护

**Windows/macOS/Linux 桌面 AI agent，边解释边绘图**

开源桌面 agent，从零编写：自研 agent 循环与工具（命令、文件、git、网页、PDF、视频帧）、自研绘图引擎（43 种图形，可在位编辑）与自研浏览器工具（带编号元素的页面读取、自主点击输入）。支持多模型同时作答、计划与步骤校验、例程任务、多层级记忆与 Agent Skills 格式。基于 Electron 打包，提供三平台安装包，也提供网页免安装试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研绘图引擎，43 种图形随回答实时绘制且可在位编辑
- 自研浏览器工具，agent 在用户登录态下操作网页
- 计划步骤校验：测试/构建/文档回读未通过则步骤保持打开
- 支持同时向最多四个模型提问并合并答案

## 适用场景

- 让 agent 解释概念并伴随图表、示意图阅读
- 让 agent 在自己的登录账号下完成网页操作
- 运行定时或重复的例行检查任务
- 长周期项目中维护跨会话记忆与 AGENTS.md 指令

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: OpenGhost is an open desktop agent for Windows, macOS and Linux. It runs commands, edits files, keeps git and works
> L40: - **The agent.** The loop, the tools (commands, files, git, web search, pages, PDFs, video frames), the approval ca
> L46: The app stands on two things only: Electron, which gives it a window, and Anthropic's official SDK, which talks to 

## 星数曲线

```mermaid
xychart-beta
    title "ANDRETRIPOL/OpenGhost 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 274 --> 652
    line [305, 307, 315, 319, 325, 331, 405, 443, 477, 516, 533, 558, 565, 568, 588, 593, 595, 604, 607, 610, 609, 615, 618, 621]
```

2026-12-02 305 → 2026-12-31 621（+316）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8f4ff4cc3144` · [字段定义](../../DATASET.md)*
