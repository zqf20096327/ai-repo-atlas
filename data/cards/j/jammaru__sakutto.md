# jammaru/sakutto

⭐ 341 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/jammaru/sakutto) · [官网](https://chrome.google.com/webstore/detail/mhlbjjijfkoghmcjndgdimhdlfkhadfl) · 个人维护

**浏览器本地翻译扩展：PLaMo 在设备端翻译网页/PDF/视频字幕**

非官方 Chrome 与 Firefox 扩展，用本地 LLM（默认 PLaMo 3 Translate，经固定的 wllama 构建跑在 WebGPU 或 CPU）在设备端翻译网页、PDF（含扫描件与 OCR）、图片、视频字幕、选中文本与正在输入的文字。全部翻译默认在本地运行，无账户、无广告、无遥测；模型从 Hugging Face 下载并用 SHA-256 校验。PLaMo 支持 53 种语言双向翻译；Chrome 上另有 11 种 PLaMo 不支持的目标语言回退到 Chrome 内置翻译器，Firefox 仅用 PLaMo。支持术语表、简单日语（やさしい日本語）目标，以及实验性的本地 OpenAI 兼容服务器（mlx_lm.server、LM Studio、Ollama、llama-server 类）。模型权重不在仓库内，需接受 PLaMo 许可后一次性下载（0.8B Q4_K_M 约 546 MB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端翻译网页、PDF（含扫描件 OCR）、图片、视频字幕与输入文本
- PLaMo 3 Translate 53 种语言双向翻译，含 PLaMo 专属的简单日语目标
- PP-OCRv6/WarpOCR 设备端 OCR，PDF 保留版式（双栏/表格/图注）
- 全局与按站点术语表（单表最多 5,000 词），支持 CSV 导入导出

## 适用场景

- 隐私敏感场景下整页翻译外文网页
- 在浏览器内翻译英文论文 PDF 并保留双栏排版
- 观看 YouTube/X 视频时实时翻译字幕
- 写作时把正在输入的草稿翻成目标语言

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L16: Sakutto is an unofficial Chrome and Firefox extension that translates web pages, PDFs (including scans), images, vi
> L18: For PLaMo's 53 languages, every translated line comes from PLaMo. On Chrome, Chrome's built-in translator is used o
> L121: No, not by default. Translation runs on your device, and the developer receives no page text, selections, glossary

## 星数曲线

```mermaid
xychart-beta
    title "jammaru/sakutto 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 257 --> 348
    line [264, 272, 275, 274, 279, 282, 284, 304, 307, 309, 312, 313, 316, 320, 325, 327, 328, 330, 332, 337, 339, 340, 341, 341]
```

2026-11-18 264 → 2026-12-17 341（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `842b9c736ab1` · [字段定义](../../DATASET.md)*
