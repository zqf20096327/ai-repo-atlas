# getyak/leafhour

⭐ 69 · JavaScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/getyak/leafhour) · [官网](https://leafhour.com) · 个人维护 · 中文 README

**开源个人阅读 agent：在书页上提问并溯源回原文**

开源阅读 agent 应用，覆盖 Web、iPhone/iPad 与 Mac 端：选中文本提问后展示 agent 引用的原文出处并可跳转；支持导入 PDF/EPUB/TXT/Markdown、原文与译文对照、笔记搜索导出为 Markdown。内建 agent 运行在 DeepSeek Harness 上，Mac 端可切换本机已装的 Codex CLI、Claude Code 等引擎；通过 MCP 与 A2A 协议接入外部 agent。语音朗读集成 Seed TTS 3.0、ElevenLabs 等在线语音与 Mac 端本地 Qwen3-TTS。本地运行需 Node.js 22+，agent 与 AI 翻译需配置 DEEPSEEK_API_KEY；代码采用 AGPL-3.0 许可。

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

- 回答附带引用原文出处，可从回答跳回文本
- 通过 MCP（OAuth/本地 stdio）与 A2A 网关连接外部 agent
- Mac 端可在多个本机 CLI 引擎间切换（Settings → AI Engines）
- 无 AI key 也可阅读：导入书并使用离线章节

## 适用场景

- 阅读时对疑难句子提问并核对引用出处
- 用自有 agent 通过 MCP 检索书库与原文引文
- 原文与译文对照阅读并积累可导出的笔记
- 生成周末重读计划并保存到书库

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3:  An open-source reading agent for the books you want to finish.
> L55: - **MCP gives an agent book tools.** Read the table of contents and chapters, search the original text, and retriev

## 星数曲线

```mermaid
xychart-beta
    title "getyak/leafhour 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 17 --> 73
    line [21, 64, 69, 64, 69, 69]
```

2026-12-05 21 → 2026-12-14 69（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a126f6ceb2e2` · [字段定义](../../DATASET.md)*
