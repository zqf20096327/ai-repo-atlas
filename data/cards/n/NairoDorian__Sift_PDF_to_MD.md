# NairoDorian/Sift_PDF_to_MD

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/NairoDorian/Sift_PDF_to_MD) · 个人维护

**本地把 PDF 转成 Markdown 的桌面工具，附图片描述与校验报告**

用 Rust/Tauri 构建的本地 PDF 转 Markdown 应用，面向含表格、寄存器映射、公式与图表的技术文档。以 PDF 文本层为基准值，Surya 2.5 读取表格、公式与扫描文本并逐值比对，Gemma 4（默认 E2B Q4，可选 E4B）描述图片、合并跨页表格并复核表头级别，无法核验的内容写入报告文件。输出可直接放入 Obsidian 库的文件夹，含 300 DPI 图片与逐页报告。双模型顺序运行，默认约 2.2 GB VRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 文本层为基准，表格数值逐项核验并标记未解析项
- Surya 2.5 + Gemma 4 双本地模型经 llama.cpp 官方构建运行，全程离线
- 图片以 300 DPI 提取并生成结构化描述，输出适配 Obsidian
- 提供 Windows/Linux/macOS 安装包、CLI 与从源码构建路径

## 适用场景

- 把数据手册批量转成可检索的 Obsidian 笔记
- 为 RAG/AI 助手准备带核验报告的 Markdown 语料
- 离线处理含大量表格与图表的扫描版技术文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L22: Sift turns a PDF — or an entire folder of PDFs — into clean Markdown with its figures extracted at
> L31: Two local models do the work on your GPU through official `ggml-org/llama.cpp` builds:
> L60: - **100% local and private.** No cloud APIs, no accounts, no API keys, no telemetry. Converting

## 星数曲线

```mermaid
xychart-beta
    title "NairoDorian/Sift_PDF_to_MD 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5853d2c9ea94` · [字段定义](../../DATASET.md)*
