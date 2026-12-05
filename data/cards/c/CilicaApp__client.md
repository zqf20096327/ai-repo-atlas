# CilicaApp/client

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/CilicaApp/client) · [官网](https://cilica.si) · 个人维护

**本地优先的 Markdown 笔记应用，内置 AI 助手与无 bot 会议总结**

开源桌面笔记应用：笔记以纯 Markdown 存储，支持分类、[[链接]]与关系图、版本历史、LaTeX 公式与图片内文字搜索。内置助手 Cilica 具有笔记读写权限，可分类、总结、起草跟进并改写笔记，每次编辑有 diff 与撤销，删除前询问。会议总结器录制麦克风与系统音频，通过 Whisper 在本机转录并生成含决定事项与行动项的会议笔记，无需会议 bot 加入。支持自带 AI 提供商（Anthropic/OpenAI/OpenRouter/本地 Ollama/LM Studio），笔记与转录默认留在本地，API key 存于系统钥匙串。提供三平台安装包及源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Whisper 转录会议音频，无 bot 加入，生成含说话人标签的总结
- 助手具有笔记读写权限，编辑有 diff、可撤销、删除前询问
- 自带 AI 提供商：Anthropic、OpenAI、OpenRouter、Ollama、LM Studio
- 支持从 46 个应用导入笔记，并可从 Markdown/Word/VTT/SRT 等文件导入

## 适用场景

- 会议中录音并自动生成带行动项的会议纪要，无需会议 bot
- 本地管理 Markdown 笔记并让助手整理、总结、按计划生成周报
- 从 Obsidian、Notion、Granola 等应用迁移现有笔记
- 通过本地模型（Ollama/LM Studio）离线使用 AI 功能

## 场景标签

`AI 助手` `知识库管理` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L6: Cilica is a free, open-source desktop notes app with an AI assistant and a meeting summariser. You write in Markdown
> L21: - **Meeting transcription and summaries.** Records any call app with no bot, transcribes on-device with Whisper, la
> L22: - **Bring your own AI provider:** Anthropic, OpenAI, OpenRouter, or local models through Ollama or LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "CilicaApp/client 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f1505bf52c85` · [字段定义](../../DATASET.md)*
