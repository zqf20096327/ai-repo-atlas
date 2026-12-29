# HeyMulight/human-social-copy

⭐ 37 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/HeyMulight/human-social-copy) · 个人维护 · 中文 README

**中文社交文案写作规则库：让AI生成更像真人的短帖**

一套面向 AI Agent 的中文社交媒体文案规则库，分三层组织：通用表达规则（去AI味、禁用词、句式约束）、内容场景规则（金融、图文、选题、合作brief）以及个人语气系统（内置0xMulight语气画像）。兼容 Hermes、Claude Code、Codex、Gemini 等多个 Agent，通过 GitHub 仓库形式分发，Agent 自动读取对应入口文件。MIT 许可，接受 PR 协作。语气画像默认绑定作者本人，其他用户需用附带 Prompt 采集个人语气。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层规则体系：通用表达、内容场景、个人语气系统
- 14 个禁用词与禁用句式清单、中文排版规范
- 多 Agent 入口适配（SKILL.md/CLAUDE.md/AGENTS.md/GEMINI.md/通用Prompt）
- 提供改写前后对照示例与语气采集 Prompt

## 适用场景

- 把产品更新和实测笔记改写成 X/Threads 短帖
- 为 AI 工具、GitHub 项目、crypto、美股财报类内容写作
- 为自己的过往内容建立个人语气画像后批量生成

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: 一套中文社交媒体文案规则库。你可以把它交给Hermes、Claude Code、Codex、Gemini或任何AI Agent，让AI写出的内容更像真人分享。
> L26: 1. 通用表达规则：去AI味、去套话、保留具体信息。
> L28: 3. 个人语气系统：内置`0xmulight-voice-profile.md`，让AI写得更像0xMulight本人。

## 星数曲线

```mermaid
xychart-beta
    title "HeyMulight/human-social-copy 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-29"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-25 37 → 2026-12-29 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0afe6fd182e8` · [字段定义](../../DATASET.md)*
