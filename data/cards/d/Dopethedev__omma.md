# Dopethedev/omma

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Dopethedev/omma) · 个人维护

**为 AI agent 提供图像结构化分析的 CLI 与 MCP 服务器**

以 Rust 编写的图像感知工具：一个分析引擎同时支撑 CLI 与 MCP 服务器两种前端。核心能力包括基于 Tesseract 的带框 OCR、调色板与 64×36 空间颜色网格、布局区域与 WCAG 对比度测量、表格重建、二维码解码、dHash 感知哈希及多图批量处理；可选通过 OpenAI 兼容端点调用视觉模型回答单条问题。除视觉调用外全部离线运行，输出带 schema 版本的 JSON，不可信内容标记 untrusted，非回环远端需显式配置并强制 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tesseract OCR 输出词级框、置信度、行段块与阅读顺序
- 调色板、空间颜色网格、WCAG 2.1 对比度与表格重建
- MCP 服务器提供 analyze_image / compare_images 等工具与 4 个内置 prompt 模板
- 可选视觉端点：本地（Ollama、llama.cpp、LM Studio、vLLM）或托管 OpenAI 兼容服务

## 适用场景

- 让只支持文本的模型获得截图中的文字、颜色与布局信息
- 通过 MCP 把图像分析能力接入 agent 工作流
- 对比前后两张界面图的像素、颜色与 OCR 差异
- 离线提取图片文字与二维码而不上传图像

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L7: **Give a text-only model eyes.** `omma` turns an image into structured text and JSON
> L51: An image-perception utility: one shared analysis engine behind a CLI and a
> L89: - **MCP Server** — stdio and Streamable HTTP (`omma mcp serve --http 127.0.0.1:8787`),

## 星数曲线

```mermaid
xychart-beta
    title "Dopethedev/omma 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-06", "2026-12-13", "2026-12-18", "2026-12-25"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-26 15 → 2026-12-25 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4ff067cfe7ae` · [字段定义](../../DATASET.md)*
