# boommanpro/gaia-workflow-engine

⭐ 224 · Java · MIT · 推送 2026-12-01 · [GitHub](https://github.com/boommanpro/gaia-workflow-engine) · [官网](https://boommanpro.github.io/gaia-workflow-engine/) · 组织维护 · 中文 README

**给开发者的可视化画布 AI 工作流编排引擎，支持对话建流**

基于 flowgram.ai 前端与 Java 服务端的可视化工作流平台：无限画布上拖拽编排 LLM 调用、代码执行、HTTP 请求、条件分支与循环等节点；侧栏对话可让 AI 规划并自动创建节点连线，支持单节点测试、整流试运行、token 消耗统计、cron 定时触发与版本 diff/回滚。内置 MCP 服务端，外部 Coding Agent 可接入建流。安装运行细节在 DEVELOPMENT.md，README 本体未含安装命令。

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

- 无限画布拖拽编排，节点含 LLM 调用/代码执行/HTTP/条件分支/循环
- 对话式建流：AI 分步规划并自动创建节点与连线
- 内置 MCP 服务端，支持外部 Agent 接入搭建工作流
- 版本自动记录、两版 diff 对比与 cron 定时自动化

## 适用场景

- 不写代码地设计、测试和部署 AI 工作流
- 让 Coding Agent 在画布上代为搭建工作流
- 为工作流配置定时自动运行并回溯历史版本

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Gaia — 开源可视化 AI 工作流引擎
> L22: 无限画布自由缩放、拖拽、连线，小地图、自动布局、吸附线等插件齐备；节点面板内置 LLM 调用、代码执行、HTTP 请求、字符串格式化、变量管理、条件分支（and/or 组合条件 + else 兜底）与循环。
> L37: Gaia 内置 MCP 服务端：Claude Code、DeepSeek、Cherry Studio 等任何支持 streamable-http 的 Agent，都能直接在 Gaia 里建工作流——你在画布上看它一步步搭。接入方式

## 星数曲线

```mermaid
xychart-beta
    title "boommanpro/gaia-workflow-engine 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-12-03", "2026-12-05"]
    y-axis "stars" 215 --> 225
    line [217, 216, 218, 220, 221, 223, 224, 224]
```

2026-11-02 217 → 2026-12-05 224（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `76ba99999e43` · [字段定义](../../DATASET.md)*
