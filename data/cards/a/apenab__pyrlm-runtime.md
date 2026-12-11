# apenab/pyrlm-runtime

⭐ 33 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/apenab/pyrlm-runtime) · [官网](https://arxiv.org/html/2512.24601v1) · 个人维护

**为开发者提供的递归语言模型最小 Python 运行时**

受 MIT CSAIL 论文 Recursive Language Models 启发的 Python 运行时：将大上下文作为 Python REPL 中的环境状态，LLM 编写代码检查、搜索与分块数据，并按需向更小模型发起递归子调用，实现恒定 token 用量处理大上下文。提供 RLM 主循环、Context、多类 Adapter（OpenAI 兼容/Vertex AI/自定义）、Policy 资源限制、Trace、文件缓存、按上下文大小路由的 SmartRouter，以及 Listwise/Tournament 重排器与多查询检索。需 Python 3.12+，通过 pip/uv 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- REPL 环境状态机制处理任意大上下文，恒定每步 token 用量
- 多 Adapter 接入：OpenAI 兼容 API（Ollama/LM Studio/vLLM）、Vertex AI、自定义协议
- SmartRouter 按上下文大小在直接调用与 RLM 间自动选择，4 种执行策略
- Listwise/Tournament 双重排器、多查询检索与 NDCG/Recall 评估指标

## 适用场景

- 长上下文问答与文档分析，控制 token 消耗
- 接入自有 OpenAI 兼容后端（含 Ollama/vLLM）运行 RLM 循环
- 大规模文档池的检索重排与多查询召回
- 为非标准 API 编写自定义 Adapter 驱动运行时

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Minimal Python runtime for **Recursive Language Models (RLMs)** — inspired by the MIT CSAIL paper _"Recursive Langua
> L157: Adapters connect pyrlm-runtime to any LLM provider.
> L161: Works with OpenAI, Anthropic (via proxy), Ollama, LM Studio, vLLM, and any OpenAI-compatible API.

## 星数曲线

```mermaid
xychart-beta
    title "apenab/pyrlm-runtime 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-12 32 → 2026-12-11 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c3b39242e800` · [字段定义](../../DATASET.md)*
