# Dopethedev/omma

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Dopethedev/omma) · 个人维护

**为 AI agent 将图像转为结构化文本/JSON 的 CLI 与 MCP 服务器**

一个图像感知工具：在 CLI 与 MCP 服务器后共用一个分析引擎，输出 OCR（词级框与置信度）、元数据、调色板与 64×36 空间色彩网格、布局区域，以及可选的视觉问答描述（标记为 untrusted）。除视觉调用外全部离线运行，图像不经明确配置不会离开本机。以 Rust 编写，需 Rust 1.89+ 编译，CI 提供 Linux/macOS/Windows 预编译二进制；OCR 依赖系统 tesseract 5.x（缺失则该子系统为 null）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OCR（Tesseract）含词级框、置信度与阅读顺序，双色块分割取长
- 调色板、64×36 空间色彩网格与布局区域（九格位置标签）
- 版本化 JSON 输出（schema_version 1.0），OCR/视觉内容均标记 untrusted
- MCP 服务器提供 analyze_image / compare_images / omma_capabilities 三个工具

## 适用场景

- 给纯文本模型提供截图的 OCR 与布局数据
- 让 agent 通过 MCP 分析并对比图像
- 本地离线提取图像颜色与文本信息

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L10: or hosted. One engine behind a CLI and an MCP server.
> L45: An image-perception utility: one shared analysis engine behind a CLI and a
> L46: Model Context Protocol (MCP) server. It measures what an image *is* — text,

## 星数曲线

```mermaid
xychart-beta
    title "Dopethedev/omma 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-13", "2026-12-18", "2026-12-22"]
    y-axis "stars" 4 --> 20
    line [5, 11, 15, 16, 17, 18, 19, 19]
```

2026-11-23 5 → 2026-12-22 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `62e6a0459df2` · [字段定义](../../DATASET.md)*
