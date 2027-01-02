# rootflo/wavefront

⭐ 204 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/rootflo/wavefront) · [官网](https://rootflo.ai) · 组织维护

**企业自建 AI agent 工厂：集中构建、治理与运行代理**

定位为企业 Agent Factory，在其自有基础设施上集中构建、治理与运行全公司的 AI agent。核心机制：一次接入数据库/文件/API/模型供所有 agent 复用；以 YAML 定义 agent、多 agent 工作流、聊天机器人与语音 agent；内置访问控制、行级数据权限、guardrails、审计日志与版本回滚；通过 OpenTelemetry 接入现有监控。基于 flo-ai 框架（MIT），Wavefront 本体为 AGPL-3.0，当前为 Beta。部署方式为 Helm/Kubernetes 或本地开发脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YAML 定义 agent 与多 agent 工作流，保存即版本化，可提升或回滚
- 内置访问控制、行级数据权限、guardrails、审计日志与版本控制
- 语音 agent 基于 Pipecat，支持 Twilio/Exotel 等电话与多家语音服务
- 检索结合 pgvector 向量与关键词搜索并重排，支持图像搜索

## 适用场景

- 为企业各部门搭建知识库问答与客服 agent
- 在自有云上集中管理多团队 agent 的权限与合规
- 搭建入站/出站电话语音 agent
- 构建文档抽取、数据核对等运营自动化工作流

## 场景标签

`Agent 框架` `多智能体` `RAG` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L40: Wavefront is an **Agent Factory**: one place to build, govern and run all of your company's AI agents, on your own 
> L45: 2. **Build** agents, multi-agent workflows, chatbots and voice agents in YAML, with any hosted or self-hosted LLM.
> L102:  Define agents and multi-agent workflows in YAML, built on flo-ai. Every save creates a new version, validated by 

## 星数曲线

```mermaid
xychart-beta
    title "rootflo/wavefront 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-28", "2027-01-02"]
    y-axis "stars" 201 --> 205
    line [202, 203, 204, 204]
```

2026-12-03 202 → 2027-01-02 204（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4df63d37a04e` · [字段定义](../../DATASET.md)*
