# GoogleCloudPlatform/cortex-framework

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/GoogleCloudPlatform/cortex-framework) · [官网](https://docs.cloud.google.com/cortex/docs/overview) · 组织维护

**帮助企业在 Google Cloud 上构建与治理数据产品的部署框架**

Google Cloud 官方维护的数据云解决方案框架，包含编排框架与可部署方案内容两部分：编排框架将声明式 YAML 配置编译为 Dataform 管道与 BigQuery 数据集，支持部署到 Dataform 工作区或 Git 仓库以接入 CI/CD；扩展框架允许自定义代码与核心命名空间隔离。方案内容覆盖面向 BI、机器学习与自主代理的数据产品，以及供 AI 编码助手使用的技能包和可发布到 Gemini 的数据代理模板。预配置数据源包括 SAP 与 Salesforce。部署运行在用户自己的 Google Cloud 环境中，遥测默认开启，可通过 CLI 参数关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明式配置编译为 Dataform 管道并部署到 BigQuery
- 支持部署到 Dataform 工作区或 Git 仓库（SSH/HTTPS/本地）
- 提供 AI 编码助手技能包与可发布的 BigQuery 数据代理模板
- 预配置 SAP ECC/S4HANA、Salesforce 等企业数据源接入

## 适用场景

- 在企业自有 GCP 环境中标准化构建数据基础与数据产品
- 为 BI 看板与自主代理准备可治理的分析数据层
- 通过 GitOps 流程管理数据管道的下游晋升与部署
- 让 AI 编码助手按技能包生成与校验自定义数据产品

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Google Cloud Cortex Framework provides packaged developer tooling, an enterprise orchestration framework, and ready-
> L7: The framework executes and deploys inside your own Google Cloud environment as customizable modules, letting your en
> L29:  - **Deploy conversational agents:** Provision pre-built and custom BigQuery data agent templates and publish them 

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/cortex-framework 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-02", "2026-12-14", "2026-12-20"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-21 17 → 2026-12-20 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `71e14d103446` · [字段定义](../../DATASET.md)*
