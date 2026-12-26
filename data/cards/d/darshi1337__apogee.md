# darshi1337/apogee

⭐ 153 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先浏览器扩展：隐私保护地总结文章、视频、PDF**

离线优先的浏览器扩展，对网页文章、YouTube/Bilibili 视频、播客与 RSS、PDF/DOCX/音视频文件及粘贴文本做摘要与问答。推理默认在本机进行：Chromium 走 WebGPU，Firefox 默认 WebAssembly；也可连接本机 Ollama 或 llama.cpp 服务（仅限 127.0.0.1 回环）。本地生成无需账号、API key 或后端；OpenRouter/OpenCode 远程生成需单独同意。提供 37 种输出语言翻译、来源句高亮定位、时间戳视频时间线。通过 Chrome Web Store 与 Firefox Add-ons 安装，许可为 MITNC-1.0（非 OSI 认证）。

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

- 浏览器内 WebGPU/WebAssembly 本地推理，缓存后可离线使用
- 支持本机 Ollama 与 llama-server 回环连接，拒绝非本机主机
- 覆盖网页、视频、播客/RSS、PDF/DOCX 及音视频转写等多类内容
- 摘要要点点击可滚动到原文出处，支持 37 种输出语言

## 适用场景

- 隐私敏感场景下本地总结长文章与论文
- 给 YouTube/Bilibili 视频生成交互式时间线并跳转关键片段
- 在设备上转写音频视频并带说话人标签
- 不下载模型直接提取并复制页面纯文本

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L53: - **Local by default**: Tokenization, inference, retrieval, and caching happen on your device.

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 125 --> 152
    line [127, 128, 129, 130, 129, 130, 129, 132, 136, 138, 145, 146, 147, 149, 150]
```

2026-11-27 127 → 2026-12-26 150（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9029bdf7752b` · [字段定义](../../DATASET.md)*
