# PDFMathTranslate/PDFMathReader

⭐ 102 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/PDFMathTranslate/PDFMathReader) · [官网](https://pdfmathtranslate.github.io/PDFMathReader/) · 组织维护

**科研 PDF 实时翻译阅读器：保留版式读外文文献**

基于 PDF.js、Vue 3 与 Electron 的桌面 PDF 阅读器，核心功能是在阅读时实时检测版式并翻译科学文献内容，保持公式、表格等要素完整。支持 macOS/Windows/Linux（iOS 为配套应用），提供三种翻译引擎档位（PDF Inspector 段落叠加、PDFMathTranslate、PDFMathTranslate-next），可接入主流 AI 提供商或 OpenAI 兼容 API。限制：macOS 为已测试平台；扫描版 PDF 需 OCR 而应用未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 边读边译：版式检测与翻译随阅读进行，保留公式与表格
- 三档翻译引擎：Ultra fast / Fast / Precise（PDFMathTranslate 及 -next 内核）
- 阅读辅助：缩略图/大纲/搜索、批注高亮、TF-IDF 术语强调与仿生阅读
- 翻译缓存与并发去重，PDF 渲染与版式分析保持本地

## 适用场景

- 实时阅读外文科研论文并保留原始版式
- 阅读时对照原文与译文做高亮批注
- 通过 OpenAI 兼容 API 使用自有翻译服务

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L14: Powered by PDFMathTranslate with frontier artificial intelligence.
> L20: - **Read translated documents with layouts preserved**: Keep formulas, tables, and other essential content intact.
> L153: |Fast|PDFMathTranslate|Translated PDF pages with formula preservation|

## 星数曲线

```mermaid
xychart-beta
    title "PDFMathTranslate/PDFMathReader 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 99 --> 103
    line [100, 101, 100, 101, 100, 101, 100, 101, 100, 101, 102, 102]
```

2026-11-25 100 → 2026-12-24 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `858c2360926b` · [字段定义](../../DATASET.md)*
