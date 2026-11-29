# Mohammad-Hasan-Kaman/kaman-ai-translator

⭐ 72 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/Mohammad-Hasan-Kaman/kaman-ai-translator) · [官网](https://mhkaman.com) · 个人维护

**把 PDF/EPUB 书籍翻译为波斯语等语言的桌面应用**

面向波斯语用户的桌面翻译工作室（PyQt6，Windows 安装包或源码运行），将 PDF/EPUB 整本书翻译为学术风格文本，支持英/波/阿任意方向配对。关键机制包括段落级分块与滚动上下文、逐书结构模板注入提示词、页眉页脚剔除、扫描页图像 OCR、自动质检循环、逐页保存与断点续译、Reviewed 人工核验标记；API 密钥经 Windows DPAPI 加密存储，支持暂停/恢复与 RTL HTML/Markdown 导出。翻译质量取决于用户自行配置的提供商与模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整本书批处理翻译，支持暂停/恢复/取消与跨重启断点续译
- 滚动上下文与逐书结构模板保证术语一致性
- 扫描页通过图像 OCR 翻译
- API 密钥用 Windows DPAPI 加密，无遥测

## 适用场景

- 将整本英文书籍翻译为学术波斯语
- 用本地 Ollama/LM Studio 离线翻译书籍
- 翻译过程中逐页人工审核并标记通过

## 场景标签

 · 领域:文档翻译/桌面工具

## 证据(README 行号)

> L10: **A Persian-first desktop studio that turns PDF & EPUB books into fluent, academic translations between English, Pe
> L68: - **Google Gemini** (official SDK), or **any OpenAI-compatible endpoint** — Ollama / LM Studio / llama.cpp locally,

## 星数曲线

```mermaid
xychart-beta
    title "Mohammad-Hasan-Kaman/kaman-ai-translator 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-25", "2026-11-29"]
    y-axis "stars" 46 --> 74
    line [55, 58, 59, 60, 62, 48, 69, 70, 69, 70, 72, 72]
```

2026-10-27 55 → 2026-11-29 72（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2d34097f7ccf` · [字段定义](../../DATASET.md)*
