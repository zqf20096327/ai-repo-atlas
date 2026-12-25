# SynapseKit/SynapseKit

⭐ 23 · Python · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/SynapseKit/SynapseKit) · [官网](https://synapse-kit.com) · 组织维护

**面向 Python 开发者的极简异步 LLM 应用框架**

SynapseKit 是一个 async-first 的 Python LLM 应用框架，提供 RAG 管线、ReAct/函数调用 Agent、DAG 图工作流、Agent 联邦等模块。硬依赖仅 numpy 与 rank-bm25，其余集成通过 pip extras 按需安装；统一 BaseLLM/VectorStore 接口，宣称覆盖 46 个 LLM 提供商、32 个向量库、83 个数据加载器、56 个工具。内置实时监控面板（仅标准库实现）、成本追踪、EvalCI GitHub Action 与签名审计日志。定位为生产环境构建与调试 LLM 功能的 Python 开发者。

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

- 46 个 LLM 提供商与 32 个向量库共用统一接口，pip install synapsekit[name] 按需安装
- 硬依赖仅 numpy + rank-bm25，异步与 token 级流式为默认行为
- 内置零依赖实时仪表盘（SYNAPSEKIT_LIVE=1 启动，localhost 绑定且 token 门控）
- EvalCI GitHub Action 在 PR 上运行评测集并阻止质量回归合并

## 适用场景

- 在 FastAPI 后端构建异步 RAG 或 Agent 服务
- 多提供商/多向量库之间切换而不改业务代码
- CI 中对 LLM 应用做质量回归检查
- 本地实时查看 LLM 调用、工具与成本的监控流

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L20: SynapseKit is a minimal, async-first Python framework for LLM applications: 46 LLM providers, 32 vector stores, 83 
> L117: SynapseKit is for Python developers who want to ship LLM features without fighting their framework.
> L131: |**🧠 LLM Providers**|46 providers behind one `BaseLLM` interface, auto-detected from the model name. Swap without 

## 星数曲线

```mermaid
xychart-beta
    title "SynapseKit/SynapseKit 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `28af85d7100c` · [字段定义](../../DATASET.md)*
