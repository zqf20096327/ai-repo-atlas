# ANDRETRIPOL/OpenGhost

⭐ 593 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ANDRETRIPOL/OpenGhost) · [官网](https://andretripol.github.io/OpenGhost/) · 个人维护

**面向个人用户的开源桌面 AI agent，边执行边用图形可视化讲解**

以 Electron 构建的跨平台桌面 AI agent（Windows/macOS/Linux），自带 agent 引擎、浏览器工具与绘图引擎。它能运行命令、编辑文件、使用 git、在自带浏览器中操作网页，并在回答旁生成 40 余种可编辑图形（流程图、曲线、照片、视频）。关键机制包括计划与步骤自检、三种权限模式、多层记忆与对话压缩、Agent Skills 格式支持。依赖 Electron 与 Anthropic 官方 SDK 接入 Claude；仅 beta 版本。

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

- 自研绘图引擎，支持 43 种可编辑的实时图形
- 自带浏览器工具，agent 可在用户已登录的账户内操作页面
- 计划-执行-自检机制：测试、构建、回读核对未通过则步骤不关闭
- 多层记忆系统与长对话滚动摘要压缩

## 适用场景

- 让 agent 解释一个概念并同时生成流程图或曲线图
- 让 agent 在我已登录的网页账户里查数据、汇总评论
- 给一个多步骤目标，让 agent 自主规划并在完成后提供证据
- 用 Alt+Space 从任意应用唤起快速对话执行任务

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: OpenGhost is an open desktop agent for Windows, macOS and Linux. It runs commands, edits files, keeps git and works
> L44: The app stands on two things only: Electron, which gives it a window, and Anthropic's official SDK, which talks to 

## 星数曲线

```mermaid
xychart-beta
    title "ANDRETRIPOL/OpenGhost 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 273 --> 622
    line [302, 306, 307, 306, 305, 307, 315, 319, 325, 331, 405, 443, 477, 516, 533, 558, 565, 568, 588, 593]
```

2026-11-23 302 → 2026-12-22 593（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1029f38ebef7` · [字段定义](../../DATASET.md)*
