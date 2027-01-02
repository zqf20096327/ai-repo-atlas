# pathetic777/irodori-character-asmr-sop

⭐ 30 · 推送 2027-01-01 · [GitHub](https://github.com/pathetic777/irodori-character-asmr-sop) · 个人维护 · 中文 README

**喂给 AI 编程 Agent 的 Irodori-TTS 角色 ASMR 生产 SOP**

以 Agent Skill 形式提供的文档型仓库，内含三份 SKILL.md：面向 Irodori-TTS v4-Large 的七阶段长篇日语 3D 双耳 ASMR/广播剧制作流程、v5-Small 隔离部署与双标签迁移指南、以及封面/字幕视频打包辅助技能。内容涵盖角色设定档案、样本筛选与锚点构建、脚本预算、45 表情白名单 QA、口塞演技技巧、立体声导出参数等工程要点，供 Claude Code、Cursor 等编程 Agent 直接执行。仓库本身不含代码实现，属生产流程知识资产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三份 SKILL.md：v4 七阶段 SOP、v5-Small 隔离部署迁移、字幕视频打包
- 45 官方表情白名单 QA 与合成前 Python 自动化检查门
- 约 29.2s 截断规避的同路相邻分块策略（36-48 纯日文字符）
- KU100 动态声像、离散立体声 320kbps MP3 与 48kHz WAV 导出规范

## 适用场景

- 让 AI 编程 Agent 按流程批量合成角色日语双耳 ASMR
- 从 v4-Large 迁移到 v5-Small 并做标签校验
- 为成品音频打包封面、烧录字幕并切出 Discord 预览短片

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: > 一套可直接喂给任意 AI 编程 Agent（Claude Code / Cursor / Codex / Antigravity）的 **Irodori-TTS 长篇角色 3D 双耳 ASMR / 广播剧工业级生产全流程指南（S
> L5: An open-source **Agent Skill & 7-Stage Engineering SOP** for synthesizing long-form (30–120+ min), character-faithfu
> L24: Give your AI agent `SKILL.md` directly, or drop this folder into your agent's skills directory (for example `.agent

## 星数曲线

```mermaid
xychart-beta
    title "pathetic777/irodori-character-asmr-sop 星数(近 12 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 31
    line [7, 12, 14, 16, 18, 20, 24, 25, 26, 28, 29, 29]
```

2026-12-19 7 → 2027-01-02 29（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0e9f1673a768` · [字段定义](../../DATASET.md)*
