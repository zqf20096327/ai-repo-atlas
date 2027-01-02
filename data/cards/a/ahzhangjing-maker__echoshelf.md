# ahzhangjing-maker/echoshelf

⭐ 3 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ahzhangjing-maker/echoshelf) · [官网](https://ahzhangjing-maker.github.io/echoshelf/home/) · 个人维护 · 中文 README

**本地优先的有声书工作区：听书、TTS 制作与 AI 伴读**

基于 Tauri v2 的开源有声书/电子书工作区，覆盖书架管理、多格式解析（MP3/M4B/EPUB/DOCX/PDF/MOBI 等）、TTS 听书与有声书批量合成导出（MP3/M4B）、广播剧角色识别与 AI 伴读。伴读默认 100% 离线生成章节总结、图谱与问答，可选接入本地 Ollama/LM Studio。提供全平台安装包（Windows/macOS/Linux/Android/iOS 侧载）与免安装 PWA，本地优先、零遥测，MIT 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TTS 引擎适配层：内置离线神经语音、系统 TTS、Kokoro/Piper/Edge-TTS 与兼容 API
- 有声书制作工坊：批量合成、导出带 ID3v2.3 标签的 MP3 与 M4B 章节包
- AI 伴读默认全离线生成总结/图谱/问答，可选直连本地 Ollama/LM Studio
- 多格式书库与 ABS/OPDS/RSS/LibriVox 双库直连

## 适用场景

- 本地电子书与音频书一站式管理与收听
- 将 TXT/EPUB 文本批量合成为有声书并导出 M4B
- 离线环境下的阅读总结与问答伴读
- 无网环境用本地大模型增强阅读体验

## 场景标签

`语音合成` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L9: Open-source AI Audiobook Workspace.
> L44: - **本地优先 & 默认隐私保护**：不强制登录、零遥测，默认绝不上传你的本地书籍、音频、书签或笔记；API 密钥与 WebDAV 密码仅留存本机，导出备份时自动脱敏清除。
> L79: - **AI 智能伴读**：默认 100% 离线即可生成单章总结、全文概览、SVG 人物共现关系图谱、原文引用问答与笔记整理，可选直连本地 Ollama / LM Studio，明确区分原文引用与 AI 生成内容。

## 星数曲线

```mermaid
xychart-beta
    title "ahzhangjing-maker/echoshelf 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4717a6be80af` · [字段定义](../../DATASET.md)*
