# wunderkind2k1/ai-pdf-renamer

⭐ 23 · Go · MIT · 推送 2026-11-08 · [GitHub](https://github.com/wunderkind2k1/ai-pdf-renamer) · 个人维护

**本地 LLM 批量按 PDF 内容生成描述性文件名的工具**

Go 编写的命令行工具：扫描 glob 匹配的 PDF，默认以视觉语言模型将页面转图分析（每文档最多 3 页），失败时回退 OCR（ocrmypdf）提取文本，再由本地 LLM 生成文件名，过滤非法字符并可限制长度。默认对接 LM Studio 本地服务，也可经环境变量指向任意 OpenAI 兼容 API。支持交互确认或 -auto 批量重命名，提供日志与测试套件；需安装 Go 1.21+ 及 ocrmypdf、curl、jq、Ghostscript。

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

- 视觉模式（默认）与 OCR 模式双通道，视觉失败自动回退 OCR
- 默认 LM Studio 本地服务，兼容任意 OpenAI 风格 API（环境变量配置）
- 交互确认与 -auto 自动重命名两种处理方式，支持自定义 prompt 与文件名长度上限

## 适用场景

- 把下载的论文重命名为含标题与作者的可读文件名
- 批量整理扫描的发票与合同文件
- 清理下载文件夹里 document(3).pdf 之类的杂乱命名

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **AI PDF Renamer** is a powerful tool that automatically renames PDF files based on their content using AI. By lever
> L27: - Generates concise, descriptive filenames using local AI models (LM Studio by default, any OpenAI-compatible API v
> L42: The default model is `google/gemma-4-e4b`, a small multimodal model used to analyze PDF pages as images.

## 星数曲线

```mermaid
xychart-beta
    title "wunderkind2k1/ai-pdf-renamer 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-19", "2026-12-26"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-27 21 → 2026-12-26 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b11b6c13e0f5` · [字段定义](../../DATASET.md)*
