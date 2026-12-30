# kirinonakar/AItranslator

⭐ 15 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/kirinonakar/AItranslator) · 个人维护

**桌面翻译与摘要应用：调用本地或云端 LLM 生成译文**

基于 Tauri 2（Rust + React/TypeScript）构建的桌面应用，提供流式文本翻译与摘要、UTF-8 文本文件翻译、长文本自动分块，源语言可自动检测，支持 9 种目标语言。通过 OpenAI 兼容 chat completion API 接入本地提供方（LM Studio、Ollama）与云端提供方（Google Gemini、Cerebras、Ollama Cloud、OpenRouter 等），云密钥经 Windows Credential Manager 存储。Rust 后端负责 API 调用、流解析、分块与取消，结果保存至 ./output 并自动递增命名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式输出文本翻译与摘要，支持 UTF-8 文件翻译与长文本自动分块
- 接入本地提供方（LM Studio、Ollama）与多家云端 OpenAI 兼容 API
- 模型列表自动同步，云 API 密钥存于 Windows Credential Manager
- 任务可停止/取消，译文自动命名保存到 output 目录

## 适用场景

- 长文档或代码文件的整篇翻译
- 不联网调用本地模型翻译文本以处理敏感内容
- 网页/技术文档多语言摘要
- 在多种语言（韩/日/中/英/欧语）间互译

## 场景标签

 · 领域:翻译/文本处理工具

## 证据(README 行号)

> L3: AI Universal Translator is a desktop translation and summarization app built with Tauri, Rust, TypeScript, and React
> L11: - Text translation with streaming output
> L12: - Text summarization with streaming output

## 星数曲线

```mermaid
xychart-beta
    title "kirinonakar/AItranslator 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `76aaf3f500bd` · [字段定义](../../DATASET.md)*
