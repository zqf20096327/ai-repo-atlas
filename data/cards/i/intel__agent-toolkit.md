# intel/agent-toolkit

⭐ 66 · Shell · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/intel/agent-toolkit) · 组织维护

**面向 Intel 平台的企业级 Agentic AI 部署工具包**

提供一套可部署于 Intel Xeon 与加速器上的开源 agentic AI 基础设施：通过 Toolkit Manager 安装器（git clone 后脚本安装）拉起 LiteLLM API 网关、Redis 短期记忆、PostgreSQL+pgvector 长期记忆、Agent 沙箱与 Langfuse 观测组件。应用保持 OpenAI 兼容 API，LangGraph、CrewAI 等框架只需改 base URL 和 key 即可接入；数据与权重留在本地硬件。内存、工具与协调在 CPU 上运行，GPU 非必需；支持单节点、多节点、Docker Compose 及机架级部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容网关 + 推理路由（vLLM/SGLang/云 LLM）+ agent 记忆（Redis、pgvector）+ 沙箱代码执行 + Langfuse 观测的一体化技术栈
- 框架无关：LangGraph/CrewAI/OpenClaw/Microsoft Agent Framework 通过标准接口接入，本仓库提供其运行的基础设施
- 默认路径无需 GPU：记忆、工具与协调在 Intel Xeon CPU 上运行
- 提供单节点、多节点、Docker Compose 及 Intel Arc GPU 等多种部署方式

## 适用场景

- 在企业自有硬件上私有化部署 agent 技术栈，避免数据离开本地
- 为已有的 LangGraph/CrewAI agent 补齐网关、记忆、沙箱与观测能力
- 从单节点原型扩展到多节点/机架级生产部署

## 场景标签

`Agent 记忆` `模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L14: > An agentic AI stack with an API gateway, inference routing, agent memory, sandboxed code execution, and observabi
> L39: The toolkit is framework-agnostic. Agents built with LangGraph, CrewAI, Microsoft Agent Framework, OpenClaw, or any

## 星数曲线

```mermaid
xychart-beta
    title "intel/agent-toolkit 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 53 --> 67
    line [54, 55, 56, 58, 59, 60, 64, 65, 66, 66]
```

2026-11-23 54 → 2026-12-22 66（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a8909e3675d7` · [字段定义](../../DATASET.md)*
