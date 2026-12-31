# cloakyard/cloakpdf

⭐ 16 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cloakyard/cloakpdf) · [官网](https://pdf.cloakyard.com) · 组织维护

**浏览器本地运行的隐私 PDF 工具箱，含文档问答 AI**

完全在浏览器端处理 PDF 的编辑与工具集，文件不上传服务器：单文档提供 Photoshop 式画布编辑器，含 22 个工具（标注签名、页面操作、涂抹加密、水印页码等）与 7 个独立工具（合并、转换、加密、证书签名、对比）。AI 部分为 Ask your PDF：在浏览器内运行检索增强问答管线，模型权重从 Hugging Face 下载一次后缓存、可离线，无需 API key。以 PWA 形式提供，支持部署到 Cloudflare Workers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个编辑器工具与 7 个独立工具覆盖标注、加密、合并、签名等
- Ask your PDF 在浏览器内运行完整 RAG 问答管线，无需 API key 或服务器
- 模型权重首次下载后缓存，可离线使用
- 可安装 PWA，缓存工具离线可用

## 适用场景

- 不上传文件地编辑、签名、加密敏感 PDF
- 离线向本地文档提问并检索答案
- 合并多格式图片生成 PDF

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15: A private PDF editor and toolkit that processes documents in your browser. Open a PDF to edit, annotate, redact and
> L34: - **🤖 On-device AI** — _Ask your PDF_: chat with a document using a small model that runs entirely in your browser,
> L51: **Ask your PDF** runs a full retrieval-augmented Q&A pipeline in the browser — the model weights download once from

## 星数曲线

```mermaid
xychart-beta
    title "cloakyard/cloakpdf 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `5daf5ac3dc96` · [字段定义](../../DATASET.md)*
