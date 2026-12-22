# apenab/pyrlm-runtime

⭐ 33 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/apenab/pyrlm-runtime) · [官网](https://arxiv.org/html/2512.24601v1) · 个人维护

**递归语言模型（RLM）最小 Python 运行时：用 REPL 处理超长上下文**

基于 MIT CSAIL 论文《Recursive Language Models》实现的 Python 运行时：将长上下文作为 Python REPL 中的环境状态，LLM 通过写代码检查、检索、分块数据，并在需要时递归子调用更小的模型，使每步 token 用量恒定。提供 OpenAI 兼容、Vertex AI、GenericChat、Fake 四类适配器，带 Policy 资源限制、Trace 执行记录、文件缓存、按上下文大小自动路由的 SmartRouter，以及两种文档重排器与 nDCG/recall 评估指标。以 pip/uv 包形式分发，需 Python 3.12+，支持为 MCP 客户端提供检索服务。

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

- 上下文驻留 REPL 环境，LLM 写代码检查、检索并递归子调用小模型
- 多种适配器：OpenAI 兼容（Ollama/LM Studio/vLLM）、Azure OpenAI、Vertex AI、自定义协议
- Policy 步数/token 预算限制、Trace 逐步记录与 finish_reason 终止原因
- SmartRouter 自动选择基线/RLM 路径，附 Listwise/Tournament 两种重排器与评估指标

## 适用场景

- 单次调用无法装下的超长文档问答与分析
- 为不同 LLM 后端构建递归子调用流水线
- 检索结果池的 LLM 重排与 nDCG/recall 评估
- 为 MCP 客户端提供检索服务

## 场景标签

`文档问答` `Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Minimal Python runtime for **Recursive Language Models (RLMs)** — inspired by the MIT CSAIL paper _"Recursive Langua
> L7: RLMs solve the long-context problem: instead of sending huge contexts directly to an LLM (which truncates or degrade
> L157: Adapters connect pyrlm-runtime to any LLM provider.

## 星数曲线

```mermaid
xychart-beta
    title "apenab/pyrlm-runtime 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-22"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-23 32 → 2026-12-22 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2c27bcf9005a` · [字段定义](../../DATASET.md)*
