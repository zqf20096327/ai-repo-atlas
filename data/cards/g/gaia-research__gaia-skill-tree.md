# gaia-research/gaia-skill-tree

⭐ 23 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/gaia-research/gaia-skill-tree) · [官网](https://gaiaskilltree.com/) · 个人维护

**AI agent 技能的开放登记册：验证、评级并按树状图归档技能**

Gaia 是一个开放的 AI agent 技能登记册，将社区提交的技能组织为带星级分级的技能图（0★ 至 6★）。提交者通过 CLI 扫描本地仓库中的技能并推送，项目按证据类型（论文、repo、benchmark、同行评审等 9 类）与等级（Platinum 至 Grey）计算 Trust Magnitude，并公开 Trust Ledger。分发方式包括 shell 安装脚本、pip/pipx、Windows 安装器，另提供只读 JSON API、交互式 TUI，以及面向 Claude Code 的 Skill Heaven 插件（内置 MCP server，/summon 按需调用）。由个人维护，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将技能组织为树状技能图，含 0★–6★ 星级分级与技能融合（fuse）机制
- 9 类证据类型与 Platinum–Grey 证据等级构成 Trust Magnitude 评级体系
- 提供 gaia CLI（init/scan/push/skills 等 27 个子命令）与交互式 TUI
- 只读 JSON API（无认证、无限流）与 Agent Discovery 端点支持程序化抓取

## 适用场景

- 把我自己写的 agent 技能提交登记，获得署名与星级评级
- 在 Claude Code 中通过 /summon 按需调用已登记的技能
- 通过 JSON API 程序化浏览和抓取技能目录
- 按证据等级查找可信的社区技能

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: Gaia is not a marketplace of skills, or an installer of some sorts. What we do is we verify your skill, check its ca
> L34: **Keywords:** AI Agent Skill registry • Evidence-Backed Skill Graph • Capability Graph • Model Context Protocol • A
> L92: |1|`arxiv`|scientific papers|

## 星数曲线

```mermaid
xychart-beta
    title "gaia-research/gaia-skill-tree 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-25 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f8e591a2516f` · [字段定义](../../DATASET.md)*
