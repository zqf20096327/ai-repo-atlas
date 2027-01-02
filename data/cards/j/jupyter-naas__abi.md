# jupyter-naas/abi

⭐ 182 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jupyter-naas/abi) · [官网](https://naas.ai) · 组织维护

**开源 AI 操作系统：把 LLM 锚定到组织本体上构建 agent 平台**

ABI（Agentic Brain Infrastructure）以模块为单位组织系统：每个模块包含 agent、应用界面（Web UI/REST API/CLI）、外部 API 连接器、OWL/Turtle 本体、作业、管线与工作流。知识图谱基于 BFO 顶层本体标准，各基础设施以可换适配器抽象（三元组库、向量库、消息总线等），社区版全栈以 Docker 容器交付，企业部署可换为托管云服务或 Kubernetes。定位为 Palantir 的开源替代。由 NaasAI、OpenTeams、University at Buffalo、NCOR 协作开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化架构：agent、本体、集成、管线、工作流打包为单行启用的模块
- 可换适配器的基础设施抽象：Fuseki/Qdrant/PostgreSQL/NATS 等社区实现，企业可换云服务
- 知识图谱基于 ISO/IEC 21838-2 BFO 本体标准
- 提供 Web UI、每个 agent 一个 REST 端点与终端 CLI 三种交互面

## 适用场景

- 在自有数据上搭建基于本体的组织知识图谱与 agent 系统
- 通过 REST API 把 agent 集成到自有工具或脚本
- 替代多个拼装工具，跑通从数据摄取到 UI 的完整栈

## 场景标签

`知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: ABI (Agentic Brain Infrastructure) is the open-source AI Operating System that grounds LLMs in your organization's o
> L58: Every agent is exposed as a REST endpoint. Useful for integrating ABI into your own tools, triggering agents from s

## 星数曲线

```mermaid
xychart-beta
    title "jupyter-naas/abi 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 174 --> 183
    line [175, 177, 178, 180, 179, 180, 182, 182]
```

2026-12-04 175 → 2027-01-02 182（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `60a1871c804f` · [字段定义](../../DATASET.md)*
