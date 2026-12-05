# ANDRETRIPOL/OpenGhost

⭐ 307 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ANDRETRIPOL/OpenGhost) · [官网](https://andretripol.github.io/OpenGhost/) · 个人维护

**面向桌面用户的可视化 AI agent：执行任务并绘图讲解**

基于 Electron 的开源桌面 AI agent，覆盖 Windows/macOS/Linux，发布安装包。自带 agent 引擎（命令执行、文件编辑、git、浏览器操作、计划与权限模式）、自研绘图引擎（43 种图形随回答生成并可就地编辑）与内嵌浏览器。支持多模型并排回答、routine 定时任务、多层记忆与对话压缩、Agent Skills 格式、全局快捷聊天与迷你聊天。依赖 Anthropic 官方 SDK 接入 Claude。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自研绘图引擎，读取模型输出生成 43 种可编辑图形
- 内嵌浏览器由 agent 自主驱动，可在用户登录的账号内操作
- 多模型并排回答与融合汇总，token 用量与缓存占比统计
- routine 定时任务、记忆分层与长对话滚动压缩

## 适用场景

- 让 agent 在浏览器里用我的账号完成网页操作与信息整理
- 学习新概念时获得配图与图表的解释
- 定时让 agent 自动执行检查并汇报结果

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: OpenGhost is an open desktop agent for Windows, macOS and Linux. It runs commands, edits files, keeps git and works
> L38: - **The agent.** The loop, the tools (commands, files, git, web search, pages, PDFs, video frames), the approval ca
> L44: The app stands on two things only: Electron, which gives it a window, and Anthropic's official SDK, which talks to 

## 星数曲线

```mermaid
xychart-beta
    title "ANDRETRIPOL/OpenGhost 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 272 --> 310
    line [284, 275, 288, 293, 294, 295, 297, 299, 300, 302, 306, 307, 306, 305, 307, 307]
```

2026-11-02 284 → 2026-12-05 307（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d896281f78f6` · [字段定义](../../DATASET.md)*
