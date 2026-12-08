# partarstu/agentic-qa-framework

⭐ 39 · Python · AGPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/partarstu/agentic-qa-framework) · 个人维护

**面向 QA 团队的多 Agent 软件测试自动化框架**

QuAIA 是一个开源多 Agent 框架，覆盖从需求评审到生成测试执行报告的软件测试生命周期流程。包含需求评审、测试用例设计（生成-评审-修复循环）、事件报告创建等专职 Agent，由中央编排器管理注册、任务路由与工作流；符合 A2A 与 MCP 规范，通过 MCP server 集成 Jira、Zephyr、Xray，用 Qdrant 做向量检索与 RAG（Jira/Confluence 同步），带监控仪表盘、JWT 认证与提示注入防护服务，并生成 Allure 报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化多 Agent 架构：需求评审、测试用例设计（生成/评审/分类代理在进程内协作）、事件报告创建
- Jira 与 Confluence 的 RAG 同步：Qdrant 向量库、版本/哈希变更检测、附件离线 OCR
- 符合 A2A 与 MCP 协议，通过 MCP server 集成 Jira/Zephyr/Xray
- 提示注入检测微服务（ProtectAI 模型）与 JWT 认证的监控仪表盘

## 适用场景

- 从 Jira 用户故事自动生成、评审并发布测试用例到测试管理系统
- 将 Confluence 文档与 Jira 工单摄入向量库做 RAG 检索
- 通过仪表盘监控各 Agent 状态、任务历史与执行日志
- 为测试执行结果生成 Allure 报告

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: QuAIA™ is an open-source framework for intelligent automation of the most important software testing life cycle
> L43: * **Orchestration Layer:** A central orchestrator manages agent registration, task routing, and workflow execution.

## 星数曲线

```mermaid
xychart-beta
    title "partarstu/agentic-qa-framework 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-26", "2026-12-08"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 38, 39, 39]
```

2026-11-10 35 → 2026-12-08 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b1b509480076` · [字段定义](../../DATASET.md)*
