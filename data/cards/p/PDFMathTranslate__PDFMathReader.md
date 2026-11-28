# PDFMathTranslate/PDFMathReader

⭐ 100 · JavaScript · AGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/PDFMathTranslate/PDFMathReader) · [官网](https://pdfmathtranslate.github.io/PDFMathReader/) · 组织维护 · 中文 README

**在任意平台实时翻译并阅读科学 PDF 文献**

基于 Electron/Vue/PDF.js 的桌面阅读器，调用 PDFMathTranslate 及上游翻译内核在保留公式、表格版式的前提下实时翻译科学文档；提供三种翻译引擎（Ultra fast/Fast/Precise）、批注高亮、多语言界面与翻译缓存。桌面端提供 macOS/Windows/Linux 安装包，iOS 有配套客户端；翻译文本发送至 OpenAI 类服务，可能产生 API 费用；扫描件 OCR 与复杂版式保真不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种翻译引擎：PDF Inspector 段落叠加、PDFMathTranslate、PDFMathTranslate-next
- 边读边译，保留公式与表格版式
- 翻译文本跨文档、跨重启缓存
- 支持 OpenAI 兼容 API 自定义翻译服务，密钥经 safeStorage/Keychain 加密存储

## 适用场景

- 用中文实时阅读英文科学论文并保留公式排版
- 阅读时高亮批注并对照原文与译文
- 为不同文档选不同速度与精度的翻译内核

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L14: Powered by PDFMathTranslate with frontier artificial intelligence.
> L153: |Fast|PDFMathTranslate|Translated PDF pages with formula preservation|

## 星数曲线

```mermaid
xychart-beta
    title "PDFMathTranslate/PDFMathReader 星数(近 23 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 48 --> 105
    line [53, 59, 63, 64, 66, 76, 77, 79, 52, 82, 85, 90, 92, 94, 95, 96, 97, 98, 99, 100, 101, 100, 100]
```

2026-10-26 53 → 2026-11-28 100（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `e7e09bcc7ae8` · [字段定义](../../DATASET.md)*
