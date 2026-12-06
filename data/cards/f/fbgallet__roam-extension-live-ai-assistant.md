# fbgallet/roam-extension-live-ai-assistant

⭐ 63 · TypeScript · MIT · 推送 2026-11-04 · [GitHub](https://github.com/fbgallet/roam-extension-live-ai-assistant) · 个人维护

**Roam Research 内嵌的多模型 AI 助手扩展**

面向 Roam Research 的 AI 助手扩展：在 Roam block 中调用多种 LLM，将页面、侧边栏、引用、查询、图片与 PDF 作为上下文，生成含表格、图片、查询、Mermaid 图与代码的结构化回复。内置大量 prompt、支持自定义 prompt 模板与基于指令集的 Skills 自动化流程；提供 agentic Chat 面板、Ask Your Graph/query agents、语音听写与实时转写、表格自动补全。使用方式为按 token 计费或接入本地 Ollama/OpenAI 兼容服务器；语音转写、语音合成与图像生成需 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Roam block 内直接调用多种 LLM 并支持拖放/自然语言方式组织上下文
- Ask Your Graph 与 query agents 支持对整个知识库提问与自然语言查询
- 语音听写与实时转写；附件支持 .md/.csv/.docx 等多种格式（部分仅限 OpenAI 模型）
- 支持本地 Ollama 或 OpenAI 兼容服务器作为免费模型来源

## 适用场景

- 在 Roam 笔记中直接生成、翻译、改写结构化内容
- 对个人知识图谱进行自然语言问答与高级查询
- 用 Skills 将常用指令与资源固化为自动化流程

## 场景标签

`AI 助手` `知识库管理` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L3: **AI Assistant tailor-made for Roam: the power of all the latest LLMs instantly accessible in Roam. Interact with yo
> L59: OpenAI and Anthropic currently provide the most tested models for Live AI, but many other options are available. Fo
> L124: - **MODEL**: the AI model (LLM) that will generate a response according to your instructions. In Live AI context m

## 星数曲线

```mermaid
xychart-beta
    title "fbgallet/roam-extension-live-ai-assistant 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-12", "2026-12-06"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-11-06 62 → 2026-12-06 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `372aad8cb169` · [字段定义](../../DATASET.md)*
