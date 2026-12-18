# kjarni-ai/kjarni

⭐ 50 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kjarni-ai/kjarni) · [官网](https://kjarni.ai) · 组织维护

**给各语言开发者的本地 transformer 推理库，覆盖嵌入/分类/转写等**

Kjarni 是一个以 Rust 从零实现的 transformer 推理引擎，打包为单个共享库，提供 Python、C#、Go、Rust、C++、浏览器 WASM 与 CLI 七种绑定，所有绑定共用同一 C ABI。支持嵌入、分类、重排序、混合检索、对话、语音转文本、摘要、翻译与以文搜图，模型首次使用时自动下载并缓存，之后可完全离线运行。内置 kjarni serve 提供 OpenAI 兼容 HTTP API，kjarni mcp 向 MCP 客户端暴露本地工具。Python 版无任何依赖，向量输出与 sentence-transformers 匹配到四位小数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单库覆盖 7 种语言绑定，同一 C ABI 保证各语言输出一致
- kjarni serve 提供 OpenAI 兼容端点及 Cohere/Jina 格式 rerank
- kjarni mcp 向 Claude Code、Cursor 等客户端暴露本地语义搜索/转写/摘要工具
- 纯本地运行，无 API key，数据不出机器

## 适用场景

- 在 .NET 或 Go 应用里加语义搜索而不搭 Python 服务
- 法律/医疗等数据不能外传的场景做本地嵌入与 RAG
- 给 MCP 客户端添加本地文档搜索、图片搜索和字幕生成工具

## 场景标签

`RAG` `语义搜索` `语音识别` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L14: Kjarni is a transformer inference library: local AI inference as one native engine for Python, C#, Go, C++, Rust an
> L235: ## As an OpenAI-compatible server
> L271: ## For AI agents (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "kjarni-ai/kjarni 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 38 --> 51
    line [39, 41, 43, 44, 45, 46, 47, 50]
```

2026-11-27 39 → 2026-12-18 50（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6826b3b9f1f6` · [字段定义](../../DATASET.md)*
