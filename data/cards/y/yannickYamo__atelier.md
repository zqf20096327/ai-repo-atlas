# yannickYamo/atelier

⭐ 3 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yannickYamo/atelier) · 个人维护

**从你的已发表作品学习文风、代写并核查事实的写作 CLI**

Atelier 是一个命令行工具：从用户选定的成稿中学习写作习惯，向用户提出至多三个只有作者能回答的问题，然后以该文风生成新作品；生成后逐句核查人名与数字是否出自用户笔记、检测从旧作复制的段落与违背用户自定规则的句子并逐条列出。支持 --method 规则文件与 --always 全局修正，同时作为 skill 安装进 Claude Code，可通过 `atelier setup` 供 Claude Code 或 Codex 调用。要求 Node 22+ 与 ANTHROPIC_API_KEY 或任意 OpenAI 兼容后端；README 自报测试中有约 1/5 干净草稿被误标记。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从成稿学习写作习惯，每条习惯附用户原句对照
- 生成后核查：编造的数字/人名、复制的段落、违背自定规则的句子逐条列出
- 作为 skill 安装进 Claude Code，atelier setup 供 Claude Code/Codex 调用
- 支持 OpenAI 兼容后端，数据只存 ~/.atelier、无遥测

## 适用场景

- 写 newsletter 或技术博客，保持个人文风
- PM/PMM 产出备忘录与统一口径的稿件
- 内容团队为不同客户/声线各建一个 agent
- 核查草稿中无出处的数字与人名

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9:  Your best work goes in. Atelier learns your taste and shows each habit beside a sentence of yours. It writes every 
> L83: You need Node 22 or later and an `ANTHROPIC_API_KEY`, or any OpenAI-compatible backend. `atelier check` tests the k
> L85: **In Claude Code.** The build installs the agent as a skill. Ask for a piece the way you'd ask a colleague:

## 星数曲线

```mermaid
xychart-beta
    title "yannickYamo/atelier 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `25e09da3a5da` · [字段定义](../../DATASET.md)*
