# getyak/leafhour

⭐ 67 · JavaScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/getyak/leafhour) · [官网](https://leafhour.com) · 个人维护 · 中文 README

**开源阅读 agent：边读书边提问，答案附原文出处**

开源阅读 agent 应用，围绕电子书提供带引用的问答：选中句子提问，agent 按需读取当前书的相关段落作答，答案可跳转原文出处。支持导入 PDF/EPUB/TXT/Markdown，扫描页可配置 OCR；提供原文对照翻译（AI 翻译需 DEEPSEEK_API_KEY）、高亮/笔记/反思记录、跨书搜索 `/recall`、以及 Seed TTS 3.0 等在线朗读与 Mac 端 Qwen3-TTS 离线合成。阅读与导入无需 AI key；提供 Web/iOS/macOS 三端，Mac 端可切换 Codex CLI、Claude Code 等外部引擎，并通过 MCP/A2A 连接自己的 agent。代码 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选句提问，答案带可跳转的原文引用，默认范围限当前书
- MCP 工具（reader_get_chapter/reader_search 等）与 A2A 网关接入自有 agent，授权按书粒度、默认只读
- 原文与 AI 翻译对照阅读，直译与意译分开保存
- 在线朗读支持 Seed TTS 3.0/Qwen/MiniMax/ElevenLabs，Mac 端 Qwen3-TTS 离线合成

## 适用场景

- 读英文书时选句提问并核对原文出处
- 原文与译文并排对照阅读外文书
- 把自己的 agent 通过 MCP 接入书库做跨章检索与重读计划
- 在 Mac 上离线听书并保持页面跟随朗读位置

## 场景标签

`文档问答` `语音合成` `知识库管理` `OCR` · 领域:内容生成

## 证据(README 行号)

> L9: **Leafhour is an open-source reading agent.** Ask about a sentence, check the passage the answer cites, and read on.
> L98: - **MCP gives an agent book tools.** Read the table of contents and chapters, search the original text, and retriev
> L49: For the reading agent and AI translation, create `.env` from `.env.example` and set `DEEPSEEK_API_KEY`. See configu

## 星数曲线

```mermaid
xychart-beta
    title "getyak/leafhour 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-20", "2027-01-02"]
    y-axis "stars" 17 --> 73
    line [21, 64, 69, 64, 69, 67, 67]
```

2026-12-05 21 → 2027-01-02 67（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2915458dac6d` · [字段定义](../../DATASET.md)*
