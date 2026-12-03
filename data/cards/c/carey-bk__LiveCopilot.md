# carey-bk/LiveCopilot

⭐ 89 · Swift · MIT · 推送 2026-11-30 · [GitHub](https://github.com/carey-bk/LiveCopilot) · [官网](https://carey-bk.github.io/LiveCopilot/) · 个人维护 · 中文 README

**给面试/会议用户的 macOS 实时转录与回答提示助手**

原生 macOS 应用，面向面试、会议与学术讨论场景：实时转录语音，从本地导入的文档中检索相关段落，在悬浮窗流式输出回答建议，并可记录历史引用。语音识别、文档检索、自动触发三个环节均提供本地模型选项（Arctic、Laya 内置，Zipformer/Paraformer 可选下载），回答生成需用户自备 OpenAI、DeepSeek、Qwen、GLM、Kimi 或兼容 Chat Completions 端点的 API key。通过 DMG 安装包分发，Apple Silicon/Intel 均支持；无内置 OCR 与说话人分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音识别、检索（Arctic）与自动触发（Laya）均可本地运行，安装包内置模型
- 回答服务可选 OpenAI、DeepSeek、Qwen、GLM、Kimi 或兼容 Chat Completions 端点
- 导入 PDF/Markdown/TXT/DOCX 建立知识索引，回答附来源段落引用
- 英文/简繁中文三语界面，API key 存本地 Keychain

## 适用场景

- 面试中实时获取基于自己文档的回答提示
- 会议记录并回看问答与引用出处
- 需要本地语音识别与本地检索的隐私敏感场景

## 场景标签

`AI 助手` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: A native macOS assistant for interviews, meetings and academic discussions. LiveCopilot transcribes speech, retrieve
> L44: 3. **Connect your analysis service.** Choose OpenAI, DeepSeek, Qwen, GLM, Kimi or a compatible streaming Chat Compl
> L56: |Document indexing and retrieval|Local Arctic (included) or OpenAI Embeddings|Arctic runs locally. OpenAI Embedding

## 星数曲线

```mermaid
xychart-beta
    title "carey-bk/LiveCopilot 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-14", "2026-11-18", "2026-11-28", "2026-11-29", "2026-12-03"]
    y-axis "stars" 83 --> 90
    line [84, 86, 87, 88, 89, 89]
```

2026-11-08 84 → 2026-12-03 89（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e507496893be` · [字段定义](../../DATASET.md)*
