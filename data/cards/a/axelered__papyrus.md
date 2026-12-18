# axelered/papyrus

⭐ 107 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/axelered/papyrus) · [官网](http://docs.axelered.com/papyrus) · 组织维护

**自托管文档处理 API：供 AI 应用读取转换任意文档**

以单一 Docker 服务形式提供的文档引擎：接收 PDF、Office、EPUB、HTML、邮件、图片、ZIP 等输入，输出 Markdown 或按 embedding 模型尺寸切块的文本，另提供页面渲染、缩略图与无头 Chromium 截图。文件在容器内独立 worker 进程中解析，崩溃或挂起的文件只导致单个请求失败；URL 走 SSRF 防护。OCR 可指向自有 GPU 上的 Qwen VL（vLLM/Ollama）或 Mistral，Auto 模式仅在文本层不可用时调用模型。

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

- 一个服务替代 LibreOffice/pdfium/Chromium/OCR 的解析栈
- worker 进程隔离解析不可信文件，SSRF 防护与像素上限检查
- OCR 后端可配置：自托管 Qwen VL（vLLM/Ollama）或 Mistral，切换仅改配置
- 支持按 token 上限输出 RAG 就绪的 chunk，附 Python/TypeScript SDK 与 Helm chart

## 适用场景

- 为 RAG 流水线把 PDF/Office 文档批量转成 Markdown 或分块文本
- 让 agent 应用通过一个 API 读取用户上传的任意格式文件与网页
- 对扫描件与图片做 OCR 且要求页面数据不出内网
- 生成文档缩略图与网页截图用于应用预览

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **Everything your AI does with documents, behind one self-hosted API. Papyrus reads, converts and renders any file o
> L20: 🔍 **OCR on your own GPUs or through Mistral.** Point Papyrus at a Qwen VL model on vLLM, Ollama or any OpenAI compa
> L45: `{"options": {"chunking": {"maxTokens": 512}}}` to get the Markdown chunked ready for RAG. See more in the

## 星数曲线

```mermaid
xychart-beta
    title "axelered/papyrus 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-18"]
    y-axis "stars" 12 --> 115
    line [20, 61, 70, 73, 86, 96, 105, 106, 107, 107]
```

2026-11-27 20 → 2026-12-18 107（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c41fe317a7bf` · [字段定义](../../DATASET.md)*
