# chenxupeng1990-eng/qifei-proposal-skill

⭐ 135 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/chenxupeng1990-eng/qifei-proposal-skill) · 个人维护 · 中文 README

**给 AI Agent 用的商业提案生产与离线 HTML 演播 skill**

一套安装在 Agent（如 Codex/Claude Code）技能目录中的提案生产系统：从碎片资料出发，经决策访谈、母稿工作台、视觉方向校准、逐页生产、框选评审、硬门禁校验，导出 PDF/PPTX 或编译为单文件离线 HTML 讲解台（分层动效、双屏提词）。由多个脚本在关键关口把关，批准只认 Owner。含从已有 PPTX/PDF 升维的 Lite 路线。安装到 ~/.codex/skills，需 Python3，分 codex_full/api_full/local_production/content_only 四个能力档位运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 母稿工作台与渲染页面框选评审，批准绑定版本与截图哈希
- 脚本硬门禁：上屏文字逐行比对、版面实测、配色审美审计
- 可选编译单文件 100% 离线 HTML 讲解台，含双屏投屏与分层动效
- Lite 路线从已有 .pptx/.pdf 拆包升维，三条硬护栏防改坏

## 适用场景

- 从零制作一份可上台演示的商业提案
- 把已有丑 PPT/PDF 升维成带视觉系统的演示稿
- 导出离线 HTML 讲解台用于双屏投屏演讲

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8:  一套给 AI Agent 用的提案生产与演播系统：策略、母稿、视觉、评审、交付与离线 HTML 讲解台，每一步都有人拍板、有脚本把关。
> L86: **Proposal Skill V2 管的是整条链路**：理解资料、建立观点、写成母稿、锁定视觉语言、逐页生产、吸收评论、核对交付，以及在定稿之后把方案编译成可直接上台投屏的**离线 HTML 讲解台**。Agent 负责推进，
> L250: 默认安装到 `~/.codex/skills`（已有同名目录会安全中止，确认覆盖加 `--force`）。重启 Agent 后调用 `$qifei-proposal-v2`（或 `/qifei-proposal-v2`）。

## 星数曲线

```mermaid
xychart-beta
    title "chenxupeng1990-eng/qifei-proposal-skill 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 117 --> 136
    line [118, 120, 121, 129, 134, 135, 135]
```

2026-12-06 118 → 2026-12-14 135（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8b2ec71357bc` · [字段定义](../../DATASET.md)*
