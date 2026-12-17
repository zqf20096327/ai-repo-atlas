# Mohammad-Hasan-Kaman/kaman-ai-translator

⭐ 76 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Mohammad-Hasan-Kaman/kaman-ai-translator) · [官网](https://mhkaman.com) · 个人维护

**面向书籍译者的 PDF/EPUB 整书 AI 翻译桌面应用**

Persian-first 的 PyQt6 桌面应用，将 PDF/EPUB 整书翻译为学术风格的波斯语（支持英/波/阿任意方向互译）。针对聊天窗口整书翻译失败的场景设计：段落级智能分块、滚动上下文尾、按书检测页眉页脚、结构模板注入提示词、每页即时保存与断点续翻、暂停/恢复、逐页人工审阅标记、扫描页 OCR、QC 对照复审循环。API key 经 Windows DPAPI 加密，仅本地存储；导出 TXT/Markdown/RTL HTML。仅提供 Windows 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整书批处理翻译：暂停/恢复/取消，逐页自动保存并跨重启续翻
- 质量引擎：段落级分块 + 滚动上下文尾 + 按书结构模板 + 可选 QC 复审循环
- 扫描页经图像 OCR 翻译；空白页自动跳过不计费
- 支持 Gemini、Anthropic 及任意 OpenAI 兼容端点（含 Ollama/LM Studio 本地运行）

## 适用场景

- 把整本 PDF/EPUB 教材或书籍翻译成学术波斯语
- 用本地模型离线翻译书籍内容
- 翻译过程中逐页人工校对并标记审阅状态

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: **A Persian-first desktop studio that turns PDF & EPUB books into fluent, academic translations between English, Pe
> L69: - **Google Gemini** (official SDK), **Anthropic Claude** (native Messages API), or **any OpenAI-compatible endpoint
> L46: - **Scanned pages** are not skipped: they are translated through image-based OCR.

## 星数曲线

```mermaid
xychart-beta
    title "Mohammad-Hasan-Kaman/kaman-ai-translator 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 69 --> 77
    line [70, 72, 73, 74, 75, 76, 76]
```

2026-11-18 70 → 2026-12-17 76（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `20035558d2fb` · [字段定义](../../DATASET.md)*
