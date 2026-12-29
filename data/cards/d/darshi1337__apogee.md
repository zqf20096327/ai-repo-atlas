# darshi1337/apogee

⭐ 155 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展：网页/视频/PDF/文档隐私摘要**

离线优先的浏览器扩展，对文章、视频、PDF/DOCX 等文件和粘贴文本生成摘要与问答。默认在设备端推理：Chromium 走 WebGPU，Firefox 默认走 WebAssembly；进阶用户可接入本机 Ollama 或 llama.cpp 服务（仅限 127.0.0.1 回环）。本地生成无需账号、API key 或后端；OpenRouter/OpenCode 远程生成与云端转写需逐项单独同意。支持 YouTube/Bilibili 时间线、RSS/播客、37 语言翻译、来源句高亮定位与多格式导出。以 MITNC-1.1 源码可用许可发布，上架 Chrome 应用商店与 Firefox Add-ons。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGPU/WASM 在设备端推理，本地生成无需账号或 API key
- 接入本机 Ollama 或 llama.cpp 服务，仅限 127.0.0.1 回环连接
- 摘要文章、视频、PDF/DOCX 等 14 种格式并支持本地音视频转写
- 点击摘要要点滚动定位到原文来源句；支持 37 种输出语言翻译

## 适用场景

- 阅读长文章或论文时生成要点摘要并溯源原文
- 总结 YouTube/Bilibili 视频和播客并按时间戳跳转
- 无网络或不愿上传数据的环境下本地处理敏感文档
- 将网页/文档摘要导出为 Markdown 或 PDF 存档

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L53: - **Local by default**: Tokenization, inference, retrieval, and caching happen on your device.

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 16 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 127 --> 157
    line [129, 130, 129, 130, 129, 132, 136, 138, 145, 146, 147, 149, 150, 153, 155, 155]
```

2026-11-30 129 → 2026-12-29 155（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `60b7ca459da7` · [字段定义](../../DATASET.md)*
