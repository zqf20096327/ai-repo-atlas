# JackWilson-AI/PDFReview

⭐ 4 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/JackWilson-AI/PDFReview) · 个人维护 · 中文 README

**VS Code 内 Word 式 PDF 批注，同步 AI 清单与流式翻译**

VS Code 扩展，在编辑器内对 PDF 做红色删改、插入、提问、图钉批注等 Word 风格审阅，不锁定 PDF 二进制；批注自动同步为 <file>.review.md 双向清单，复制提示词交给 Claude Code/Cursor/Antigravity/Codex，AI 修改源码后勾选状态实时回写 PDF。内置 Google/DeepL/OpenAI 兼容 SSE 流式翻译，支持本地 Ollama 离线端点与隐私 Local-Only 模式，支持 Remote-SSH。通过扩展市场或 .vsix 安装，本地构建仅需 Node.js ≥18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Word 式红线批注（删除/修改/插入/提问/图钉），零 PDF 锁定
- 批注自动同步 .review.md 清单，AI 勾选 [x] 后状态实时回写
- 双轨流式翻译：Google/DeepL/OpenAI 兼容端点与本地 Ollama
- 隐私 Local-Only 模式，仅放行 localhost 端点

## 适用场景

- 在 VS Code 中审阅 LaTeX 论文与审稿回复信，让 AI 按清单改稿
- 跨章节批注学位论文 PDF 并定位对应 .tex 文件
- 阅读外文文献时划词流式翻译，离线环境用 Ollama

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: > **Select text or drop a pin on any PDF → Instant dual-track translation & Word-style redline comments → Auto-sync
> L34: |**Reading & Translating Literature**|Any `.pdf`|Instant selection translation (Google / DeepL) + on-demand **`✨ AI
> L49:  - **OpenAI-Compatible LLM (Real-Time SSE Streaming)**: Works with **OpenAI, DeepSeek, Gemini (OpenAI-compat), Qwen

## 星数曲线

```mermaid
xychart-beta
    title "JackWilson-AI/PDFReview 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-17 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `fd13c0f9ff87` · [字段定义](../../DATASET.md)*
