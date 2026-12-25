# boommanpro/gaia-workflow-engine

⭐ 223 · Java · MIT · 推送 2026-12-12 · [GitHub](https://github.com/boommanpro/gaia-workflow-engine) · [官网](https://boommanpro.github.io/gaia-workflow-engine/) · 组织维护 · 中文 README

**可视化 AI 工作流引擎：画布编排/对话生成/部署流程**

基于 flowgram.ai 与 Java 服务端的可视化工作流平台：无限画布上拖拽节点（LLM 调用、代码执行、HTTP、条件分支、循环）编排 AI 流程，支持侧栏对话让 AI 自动创建节点连线、节点单独测试与整流试运行、cron 定时触发、版本 diff 与切换。内置 MCP 服务端，外部 Coding Agent 可通过 streamable-http 代为搭建工作流。文档提供快速部署与源码运行指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无限画布编排，节点内置 LLM 调用、代码执行、HTTP、条件分支与循环
- 对话式生成工作流：AI 分步规划、自动创建节点连线
- MCP 服务端支持外部 Agent 代建工作流
- cron 定时自动化与版本 diff、一键切换生效版本

## 适用场景

- 不写代码，拖拽搭建带 LLM 调用的自动化流程
- 用自然语言描述需求，让 AI 生成并试跑工作流
- 为工作流配置 cron 定时任务
- 让外部 Coding Agent 在画布上代为搭建流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Gaia — 开源可视化 AI 工作流引擎
> L22: 无限画布自由缩放、拖拽、连线，小地图、自动布局、吸附线等插件齐备；节点面板内置 LLM 调用、代码执行、HTTP 请求、字符串格式化、变量管理、条件分支（and/or 组合条件 + else 兜底）与循环。
> L37: Gaia 内置 MCP 服务端：Claude Code、DeepSeek、Cherry Studio 等任何支持 streamable-http 的 Agent，都能直接在 Gaia 里建工作流——你在画布上看它一步步搭。接入方式

## 星数曲线

```mermaid
xychart-beta
    title "boommanpro/gaia-workflow-engine 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-16", "2026-12-25"]
    y-axis "stars" 222 --> 225
    line [223, 224, 223, 223]
```

2026-11-26 223 → 2026-12-25 223（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `3f0a2bf25413` · [字段定义](../../DATASET.md)*
