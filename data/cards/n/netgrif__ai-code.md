# netgrif/ai-code

⭐ 18 · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/netgrif/ai-code) · [官网](https://netgrif.com) · 组织维护

**低代码流程平台模板：用 AI 助手把业务流程生成可运行应用**

Netgrif 平台的本地模板仓库：用自然语言或 Word 文档向 AI 编码助手描述业务流程，助手生成 Petriflow 应用（工作流、表单、角色、动作）并部署到容器化引擎运行。全套组件（引擎、前端门户、可视化 builder、MCP 服务、MongoDB/Elasticsearch/Redis）通过 docker compose 启动，登录、门户、任务列表与数据库开箱即有；流程中人、系统与 AI agent 协同且人拥有最终确认权。需自写 Java 模块时需 Java 21 与 Maven；生产使用需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 编码助手据自然语言/Word 描述生成 Petriflow 应用并部署运行
- 流程编排人、系统与 AI agent，human-in-the-loop 人工确认
- docker compose 一键启动全套组件，无需本地装 Java/Node/数据库
- 提供 Petriflow MCP 服务与 AGENTS.md 规则供助手调用校验

## 适用场景

- 审批/工单/入职等请求类流程的快速原型与应用生成
- 把表单与后台处理流程上线到自有服务器
- 在流程中接入 AI agent 步骤并保留人工确认

## 场景标签

`工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Netgrif AI Code** is the whole Netgrif platform on your machine, prepared for any AI coding
> L67: Netgrif is the tool for **orchestrating people, systems and AI agents in one process, with a human in the loop**:
> L109: |**Application Engine** (`netgrif/application-engine-with-mcp:7.1.1`)|The backend: interprets Petriflow, REST API,

## 星数曲线

```mermaid
xychart-beta
    title "netgrif/ai-code 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-13 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `07c03f574bb3` · [字段定义](../../DATASET.md)*
