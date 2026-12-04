# w8123/EnterpriseAgentFramework

⭐ 1,109 · Java · MIT · 推送 2026-12-03 · [GitHub](https://github.com/w8123/EnterpriseAgentFramework) · 组织维护 · 中文 README

**企业业务系统智能化改造平台：让 AI 在 OA/ERP/CRM 中查数据、办业务**

面向已有企业业务系统的智能体开发与运行平台，提供系统接入、页面/接口扫描、改造项推荐、AI Coding 任务交付、Capability 注册、Workflow 编排发布与上线治理的全流程。平台通过 SDK（Java/C#/Python/Node/Go/PHP）或 OpenAPI 导入登记业务能力，Embed 与 Page Bridge 将对话入口嵌入原页面并显式注册页面动作，按风险级别执行确认策略并保留 Trace。五服务拓扑基于 Java 17/Spring Boot，含知识库、模型中心与 EvalOps/RunOps。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 业务接口沉淀为可治理 Capability，支持多语言 SDK 注册与 OpenAPI 导入
- Agent 负责意图规划，Workflow 按已发布 GraphSpec 稳定执行并留 Trace
- 按 READ/WRITE/IRREVERSIBLE 风险级别过滤工具并强制确认，后端保留最终鉴权
- EvalOps 版本化数据集评测与 RunOps 运行证据聚合

## 适用场景

- 在 OA/ERP/CRM 原系统中嵌入 AI 助手，员工自然语言查数据、填表单
- 对存量企业系统做有代码依据的智能化盘点与改造推荐
- 通过 MCP/A2A 将企业能力发布给外部工具与远程 Agent

## 场景标签

`Agent 框架` `AI 助手` `模型评测` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7:  ReachAI · 面向企业业务系统的智能体开发与运行底座
> L79: 业务系统继续沿用原有页面、身份、权限、接口和业务规则；ReachAI 在平台侧统一提供智能体调度、工作流执行、模型接入、操作确认和运行追踪。完成基础接入后，后续新增 AI 场景可以持续复用同一套智能运行底座。
> L285: |平台后端|Java 17、Spring Boot 3.4.5、Spring AI 1.0.0、Spring AI Alibaba 1.0.0.2|

## 星数曲线

```mermaid
xychart-beta
    title "w8123/EnterpriseAgentFramework 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 928 --> 1125
    line [1003, 1016, 944, 1045, 1049, 1048, 1049, 1050, 1051, 1053, 1054, 1055, 1057, 1058, 1057, 1065, 1070, 1076, 1084, 1099, 1109]
```

2026-11-01 1,003 → 2026-12-04 1,109（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8baf8a3796c8` · [字段定义](../../DATASET.md)*
