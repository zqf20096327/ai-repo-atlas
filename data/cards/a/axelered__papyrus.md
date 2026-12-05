# axelered/papyrus

⭐ 105 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/axelered/papyrus) · [官网](http://docs.axelered.com/papyrus) · 组织维护

**自托管文档处理 API：读取、转换、渲染文件与网页**

以单一 Docker 服务形式提供的文档引擎：接收 PDF、Office、HTML、EPUB、图片、ZIP 等输入，输出 Markdown 或按 embedding 模型尺寸切分的 chunks，并支持页面渲染、缩略图与无头 Chromium 截图。文档解析在容器内 worker 进程中进行，崩溃或挂起的文件只导致自身请求失败；URL 经 SSRF 防护。OCR 可配置为自建 GPU 上的 Qwen VL 模型（经 vLLM/Ollama 等 OpenAI 兼容服务）或 Mistral OCR，auto 模式仅在文本层不可用时调用模型。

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

- 一个服务覆盖 PDF/Office/HTML/图片等多格式转 Markdown 或 chunks
- worker 进程隔离读取不可信文件，含 SSRF 防护与像素上限检查
- OCR 后端可切换：本地 GPU 上的 Qwen VL（vLLM/Ollama/OpenAI 兼容服务）或 Mistral OCR
- 提供 Python 与 TypeScript SDK 及 Kubernetes Helm chart

## 适用场景

- 为 RAG 管道批量转换文档与网页为 Markdown chunks
- 让应用不必自行集成多种文档解析器与 OCR
- 安全地解析用户上传的不可信文件
- 生成文档与网页的缩略图和截图预览

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: **Everything your AI does with documents, behind one self-hosted API. Papyrus reads, converts and renders any file o
> L20: 🔍 **OCR on your own GPUs or through Mistral.** Point Papyrus at a Qwen VL model on vLLM, Ollama or any OpenAI compa

## 星数曲线

```mermaid
xychart-beta
    title "axelered/papyrus 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 12 --> 113
    line [20, 61, 70, 73, 86, 96, 105, 105]
```

2026-11-27 20 → 2026-12-05 105（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4653088af66b` · [字段定义](../../DATASET.md)*
