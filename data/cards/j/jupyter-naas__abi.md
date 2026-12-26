# jupyter-naas/abi

⭐ 179 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/jupyter-naas/abi) · [官网](https://naas.ai) · 组织维护

**企业级开源 AI 操作系统：以本体知识图谱驱动 LLM agent 平台**

ABI（Agentic Brain Infrastructure）将 LLM agent 建立在组织本体的知识图谱之上，基于 BFO（ISO/IEC 21838-2）顶层本体标准组织数据。功能按模块组织，每个模块包含 agents、web UI/REST API/CLI 应用层、外部服务连接器、OWL 本体文件、数据管道与工作流工具。三层存储（三元组库、向量库、关系库）均以可替换适配器形式提供，社区版以 Docker 容器交付，企业版可换用云托管服务。通过 uv CLI 创建项目，支持 `abi dev up` 无 Docker 开发运行时与 docker compose 生产部署。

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

- 基于 BFO 本体的知识图谱，三元组/向量/关系存储均为可替换适配器
- 模块化架构：agents、integrations、ontologies、pipelines、workflows 打包为模块
- 每个 agent 暴露为 REST 端点，附 Web UI 与终端 CLI 交互
- abi dev 提供 Docker-less 开发运行时与确定性端口管理

## 适用场景

- 为组织数据构建基于知识图谱的 AI agent 平台
- 对接 GitHub/Salesforce/Notion 等外部服务构建自动化工作流
- 需要数据可追溯/可审计以符合欧盟 AI Act 等合规要求的企业
- 自托管部署并保持数据与逻辑的自主可控

## 场景标签

`知识图谱` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: ABI (Agentic Brain Infrastructure) is the open-source AI Operating System that grounds LLMs in your organization's o
> L89: Each infrastructure concern is abstracted as a port with a swappable adapter. Change the adapter in `config.yaml`, 
> L91: - **Triple store** (knowledge graph): Community: Apache Fuseki / Enterprise: Amazon Neptune, Stardog, Ontotext Grap

## 星数曲线

```mermaid
xychart-beta
    title "jupyter-naas/abi 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 174 --> 181
    line [176, 175, 177, 178, 180, 179, 179]
```

2026-11-27 176 → 2026-12-26 179（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `de191cf4d639` · [字段定义](../../DATASET.md)*
