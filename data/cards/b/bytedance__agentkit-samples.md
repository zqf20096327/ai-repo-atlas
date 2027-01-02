# bytedance/agentkit-samples

⭐ 517 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bytedance/agentkit-samples) · 组织维护 · 中文 README

**火山引擎 AgentKit 平台的 Agent 示例与教程合集**

字节跳动（火山引擎）维护的 AgentKit 平台官方示例仓库，包含基础教程与使用案例两类内容，覆盖从 hello_world 到多智能体协作、RAG 知识库问答、记忆管理、MCP/A2A 集成、实时语音、沙箱代码执行、企业客服等约 25 个样例。所有样例依赖 Python 3.10+、veadk-python 与 agentkit-sdk-python，Docker 可选用于本地容器构建；Runtime 层兼容 LangChain、LangGraph、Strands、Google ADK 等框架并提供迁移命令。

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

- 约 25 个分级样例：基础教程与进阶使用案例
- 覆盖 RAG、记忆管理、MCP、A2A、实时语音、沙箱代码执行等场景
- Runtime 兼容 LangChain/LangGraph/Strands/Google ADK，提供 agentkit migrate 迁移命令
- Apache 2.0 许可证开源

## 适用场景

- 为火山引擎 AgentKit 平台快速搭建并部署企业 Agent 应用
- 参考多智能体协作、RAG、记忆管理等样例实现业务智能体
- 将现有 LangChain/Google ADK 项目迁移到 AgentKit Runtime

## 场景标签

`教程课程` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: AgentKit 是火山引擎推出的企业级 AI Agent 开发平台，为开发者提供完整的 Agent 构建、部署和运维解决方案。平台通过标准化的开发工具链和云原生基础设施，显著降低复杂智能体应用的开发部署门槛。
> L66: AgentKit Runtime 原生支持主流智能体框架，已兼容 LangChain、LangGraph、Strands、Google ADK，以及基于 Bedrock AgentCore Runtime 构建的项目。无需重写现有

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/agentkit-samples 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 494 --> 518
    line [496, 498, 501, 502, 505, 504, 506, 507, 509, 510, 511, 512, 513, 516, 516]
```

2026-12-04 496 → 2027-01-02 516（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `17cfbd8f4d1a` · [字段定义](../../DATASET.md)*
