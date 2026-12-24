# partarstu/agentic-qa-framework

⭐ 39 · Java · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/partarstu/agentic-qa-framework) · 组织维护

**用多智能体自动执行软件测试流程的 QA 框架**

QuAIA 是一个多模块 Maven 项目：编排器接收 Jira webhook 与仪表盘请求，将工作路由到需求评审、测试用例设计、事件创建、UI 与 API 测试执行等 A2A 智能体，共享服务包括 RAG 同步、prompt 守卫与嵌入。全部智能体基于共享 agent_core 库（LangChain4j、Avaje Inject、Javalin、A2A Java SDK）构建，提供任务预算与 token 计量、流式进度回报、工具错误重试策略、任务取消与结构化 JSON 日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编排器接收 Jira webhook，路由到需求评审/用例设计/事件创建/UI 与 API 测试执行等 A2A 智能体
- BudgetManager 按 task/model 计量 token 用量并强制预算与请求/工具调用上限
- 工具错误回传模型决定重试，支持 A2A tasks/cancel 与流式 SSE 进度
- UI 测试执行含视觉定位、鼠标/键盘控制与视频录制（使用 OpenCV）

## 适用场景

- 用 AI 智能体自动评审需求并生成测试用例
- 自动执行 UI 与 API 测试并回报步骤级进度
- 与 Jira/Zephyr/Xray 等测试管理流程集成

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: # QuAIA™ - Quality Assurance with Intelligent Agents
> L3: This repository contains QuAIA™ as one multi-module Maven project: the orchestrator, which receives Jira webhooks an

## 星数曲线

```mermaid
xychart-beta
    title "partarstu/agentic-qa-framework 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-25 38 → 2026-12-24 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `b9d0b2d48425` · [字段定义](../../DATASET.md)*
