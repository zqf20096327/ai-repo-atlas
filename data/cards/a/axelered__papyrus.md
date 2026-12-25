# axelered/papyrus

⭐ 107 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/axelered/papyrus) · [官网](http://docs.axelered.com/papyrus) · 组织维护

**自托管文档处理 API：为 AI 应用读取、转换、渲染任意文件**

以单个 Docker 服务封装文档解析栈：接收 PDF、Office、HTML、邮件、图片、ZIP 等格式，输出 Markdown 或按嵌入模型尺寸分块的文本；LibreOffice、pdfium、Chromium 与 OCR 客户端均打包在镜像内。安全机制包括 worker 进程隔离（崩溃/挂起的文件只导致单请求失败）、SSF 防护拒绝内网地址、图片像素上限。OCR 可指向自建 vLLM/Ollama 上的 Qwen VL 模型或 Mistral OCR，auto 模式仅在文本层不可用时调用模型。附带 Python/TypeScript SDK 与 Kubernetes Helm chart。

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

- 单容器封装 PDF/Office/HTML/图片等格式解析，输出 Markdown 或 RAG 分块
- OCR 后端可配置为自有 GPU 上的 vLLM/Ollama 服务或 Mistral OCR，切换仅改配置
- worker 进程隔离与 SSRF 防护处理不可信文件
- 同一 API 提供页面渲染、缩略图与无头 Chromium 截图

## 适用场景

- 为 RAG 管道把用户上传的任意文档转成分块文本
- 应用内不直接集成解析器，统一通过 API 读取不可信文件
- 在私有网络内对扫描件做 OCR
- 为 UI 生成文档缩略图与网页截图

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: **Everything your AI does with documents, behind one self-hosted API. Papyrus reads, converts and renders any file o
> L16: 📦 **One service instead of a parser stack.** PDF, Word, PowerPoint, Excel, Outlook, HTML, EPUB, ZIP and images go i
> L20: 🔍 **OCR on your own GPUs or through Mistral.** Point Papyrus at a Qwen VL model on vLLM, Ollama or any OpenAI compa

## 星数曲线

```mermaid
xychart-beta
    title "axelered/papyrus 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-25"]
    y-axis "stars" 12 --> 115
    line [20, 61, 70, 73, 86, 96, 105, 106, 107, 107]
```

2026-11-27 20 → 2026-12-25 107（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `13be84664c32` · [字段定义](../../DATASET.md)*
