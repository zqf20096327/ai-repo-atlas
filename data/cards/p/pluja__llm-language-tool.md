# pluja/llm-language-tool

⭐ 10 · Svelte · 推送 2026-02-17 · [GitHub](https://github.com/pluja/llm-language-tool) · [官网](https://langtool.pluja.dev) · 个人维护

**纯前端文本处理工具：用任意 OpenAI 兼容 API 翻译/摘要/纠错**

零后端的浏览器端文本处理工具，调用用户自配的 OpenAI 兼容 API 完成翻译（自动检测语言）、摘要、语法风格纠正（强度可调）与内容解释，支持上传/拍摄图片做视觉翻译、抓取 URL 内容、流式输出与结果历史。文本与 API key 不经过任何中间服务器，设置与历史存于浏览器 localStorage。以 npm 构建，产物为静态站点，可部署到任意静态托管并可安装为 PWA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零后端架构，全部处理与存储在浏览器本地完成
- 支持任意 OpenAI 兼容 provider，含本地 Ollama 与自托管 API
- 图片翻译（Vision）与 URL 内容抓取（Jina AI Reader）
- 自包含分享链接，内容压缩编码在 URL hash 中

## 适用场景

- 在浏览器里翻译、摘要或纠正长文章，不留数据痕迹
- 接自托管/本地模型做注重隐私的文本处理
- 团队内通过分享链接传递带配置的处理结果

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: A privacy-focused, client-side only text processing tool powered by Large Language Models. Translate, summarize, cor
> L9: - **Zero backend** everything runs and stores locally in your browser. No accounts, no databases, no server infrastr
> L24: All processing happens in your browser. Your text and API keys never pass through any intermediary server. You conn

## 星数曲线

```mermaid
xychart-beta
    title "pluja/llm-language-tool 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `43470ff0003f` · [字段定义](../../DATASET.md)*
