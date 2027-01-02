# kent-tokyo/harumi

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/kent-tokyo/harumi) · [官网](https://kent-tokyo.github.io/harumi/) · 个人维护

**给需要读写 PDF 的开发者提供纯 Rust 的 CJK 文本回写与 Markdown 提取**

纯 Rust 实现的 PDF 处理库：读取现有 PDF 的文本与坐标，把翻译、替换或 OCR 可检索的日/中/韩文字写回文档，内嵌 CJK 字体、生成 ToUnicode 映射并做排版检查，无需 C/C++ 运行时，可面向 WASM、Lambda、Tauri。配套 harumi-ai 翻译层（读 ocrs-cjk/PaddleOCR 的 OCR JSON）与 harumi-mcp（向 MCP 客户端暴露提取/替换/合并等工具）。限制：不是 OCR 引擎或查看器，旋转/竖排/图像页需人工复核，RTL 与竖排支持不完整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 转 Markdown（extract_as_markdown）供 LLM/RAG 输入
- CJK 字体嵌入、文本替换与隐形 OCR 检索层写入
- harumi-mcp 以 MCP server 形式暴露 PDF 工具
- 纯 Rust、WASM-ready，提供 LazyDocument 按需读取大文件

## 适用场景

- 把 PDF 文档转换为 Markdown 用于 LLM/RAG 流水线
- 在保留页面内容的前提下替换 PDF 中的日/中/韩文字
- 为扫描 PDF 添加可搜索的隐形 OCR 文本层
- 给 MCP 客户端提供 PDF 提取与编辑工具

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **Pure-Rust PDF library: PDF to Markdown for LLM / RAG, CJK text write-back,
> L60: |Markdown for LLM / RAG input|`extract_as_markdown`|
> L82: `harumi-ai` provides a translation layer for digital PDFs

## 星数曲线

```mermaid
xychart-beta
    title "kent-tokyo/harumi 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6d1cebd1f542` · [字段定义](../../DATASET.md)*
