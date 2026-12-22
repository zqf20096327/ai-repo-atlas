# dowellhz/LeafReader

⭐ 12 · Swift · Apache-2.0 · 推送 2026-08-27 · [GitHub](https://github.com/dowellhz/LeafReader) · [官网](https://leafreader.space/) · 个人维护 · 中文 README

**macOS 原生 PDF/EPUB/DOCX 阅读器：AI 辅助阅读、背单词与本地朗读**

用 Swift、PDFKit 和 WebKit 构建的原生 macOS 阅读应用，覆盖阅读进度恢复、文档搜索、PDF 翻页、书架、多主题等基础阅读功能。AI 部分需用户自行配置模型服务与 API Key：选中文本解释/总结/翻译/追问、阅读笔记 AI 整理、难句拆解。另内置背单词（本地 ECDICT 词典、词频优先复习）与本地 TTS（Piper/Kokoro/Supertonic，Apple Silicon 限定），文档保存在本机。提供 pkg 安装包，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/EPUB/DOCX 统一阅读，进度恢复、搜索与多主题
- 选中文本 AI 解释/总结/翻译与阅读笔记 AI 整理
- Piper/Kokoro/Supertonic 本地朗读，中文自动切换 Kokoro
- 背单词与生词复习，本地 ECDICT 词典、可导出词表

## 适用场景

- 在 Mac 上长文档阅读并做批注和阅读笔记
- 读英文文献时选词查义、AI 解释和积累生词
- 无网络或未配置模型时仍可本地朗读和查词典

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L10: Leaf Reader 是一个原生 macOS 文档阅读器，支持 PDF、EPUB 和 DOCX。它面向长文档阅读、学习和批注场景，提供阅读进度恢复、文档搜索、浅色/护眼/深色主题、AI 问答、选中文本翻译/解释/总结、背单词和本
> L34: - AI 功能需要用户自行配置模型服务和 API Key；普通阅读不需要。
> L44: - 支持 Piper、Kokoro 和 Supertonic 本地朗读；短词和短句可回退到 macOS 系统语音。

## 星数曲线

```mermaid
xychart-beta
    title "dowellhz/LeafReader 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-22"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-10 10 → 2026-12-22 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `7165d561f67c` · [字段定义](../../DATASET.md)*
