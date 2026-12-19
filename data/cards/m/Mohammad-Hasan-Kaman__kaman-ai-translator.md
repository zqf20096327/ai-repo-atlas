# Mohammad-Hasan-Kaman/kaman-ai-translator

⭐ 82 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Mohammad-Hasan-Kaman/kaman-ai-translator) · [官网](https://mhkaman.com) · 个人维护

**整本 PDF/EPUB 书籍 AI 翻译的 Windows 桌面应用**

面向 Persian/English/Arabic/French 四种语言 12 个互译方向的 Windows 桌面应用，翻译整本或选定页范围的 PDF/EPUB 书籍。机制：提取书籍结构后按节翻译，使用全书统一术语表与结构模板，最大质量模式包含草稿加复核两轮调用，快速模式单次请求；每页完成后立即保存，支持暂停/续译/中断恢复；配额错误即停，扫描页回退为图像读取。自带 API key（BYOK，加密存储于本机 DPAPI），无自建服务器；内置可选安全连接仅用于本应用自身对被过滤/制裁提供商的请求（基于 Aether 核心、Psiphon 回退）。导出 TXT/Markdown/HTML。仅提供 Windows 安装包，未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整本/页范围 PDF/EPUB 翻译，12 个语言方向，全书术语表与结构模板
- 每页即时保存，可暂停/续译/配额停止后恢复，扫描页回退图像读取
- 支持 Gemini、Anthropic Claude 与任意 OpenAI 兼容服务器（含 Ollama/LM Studio 本地服务）
- 三语界面（Persian/English/Arabic）带 RTL/LTR 布局与 TLS 验证的可选安全连接

## 适用场景

- 将整本外文书籍翻译为波斯语/阿拉伯语等并保持术语一致
- 被过滤地区下通过内置安全连接访问 Gemini/Claude 完成翻译
- 使用本地 Ollama/LM Studio 在本机离线翻译书籍
- 分批翻译长书并逐页标注 Reviewed 后导出 HTML/Markdown

## 场景标签

 · 领域:翻译/文档处理工具

## 证据(README 行号)

> L9: **Translate a whole PDF or EPUB book — one page or the entire book — between Persian, English, Arabic and French, us
> L19: Kaman AI Translator is a Windows desktop app for long documents. A chat
> L22: modes: it extracts the book's structure, translates section by section
> L79: - **Google Gemini**, **Anthropic Claude**, or **any
> L182: - **Operating system:** 64-bit Windows 10 or Windows 11

## 星数曲线

```mermaid
xychart-beta
    title "Mohammad-Hasan-Kaman/kaman-ai-translator 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 69 --> 81
    line [70, 72, 73, 74, 75, 76, 77, 80]
```

2026-11-20 70 → 2026-12-19 80（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2ea5101466a3` · [字段定义](../../DATASET.md)*
