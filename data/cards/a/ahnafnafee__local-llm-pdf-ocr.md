# ahnafnafee/local-llm-pdf-ocr

⭐ 142 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ahnafnafee/local-llm-pdf-ocr) · [官网](https://www.ahnafnafee.dev/blog/local-llm-pdf-ocr) · 个人维护

**用本地视觉 LLM 将扫描 PDF/图片转为可搜索文档的工具**

面向需要在本地处理扫描件的 Python 用户：调用任意 OpenAI 兼容的视觉模型服务器（默认 Ollama/vLLM/llama.cpp）对页面转写，由 Surya 检测版面框，经 Needleman–Wunsch 动态规划将 LLM 行绑定到正确框，生成带可选文本层的 sandwich PDF，另支持 HTML/Markdown/text 输出。提供 FastAPI Web UI 与 CLI 两种入口，支持密集页模式与逐框裁剪回退；默认端点 localhost:1234，MIT 许可。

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

- LLM 转写 + Surya 版面检测 + DP 对齐生成可搜索 PDF
- 支持四种输出格式与密集页逐框 OCR 模式
- 接入任意 OpenAI 兼容视觉服务器（Ollama/vLLM/llama.cpp）
- 提供 Web UI 与 CLI，支持 PDF 及多种图片格式输入

## 适用场景

- 把纸质扫描件批量转成可搜索的 PDF 存档
- 对含手写笔记的文档做本地离线 OCR
- 隐私敏感场景下处理文档而不经过云端

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Turn scanned PDFs and images into fully searchable, selectable documents — with a local vision LLM.**
> L17: > **Local LLM PDF OCR** uses vision models such as `olmOCR`, `Qwen3-VL`, or `GLM-OCR` to transcribe documents and a
> L31: - **🔒 Local & Private** — Run offline with your own vision model server. Ollama, vLLM, llama.cpp, and other servers

## 星数曲线

```mermaid
xychart-beta
    title "ahnafnafee/local-llm-pdf-ocr 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 132 --> 143
    line [133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 142]
```

2026-11-18 133 → 2026-12-17 142（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `11ef5ec0bcd3` · [字段定义](../../DATASET.md)*
