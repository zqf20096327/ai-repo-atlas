# gaia-research/gaia-skill-tree

⭐ 23 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/gaia-research/gaia-skill-tree) · [官网](https://gaiaskilltree.com/) · 个人维护

**AI agent 技能的开放注册表：验证技能并按技能图谱分级收录**

Gaia 是一个开源的 AI agent 技能注册表（Apache 2.0），以技能树/能力图结构组织，核心机制是证据验证：提交的技能经 arxiv、仓库链接、同行评审、benchmark 等 9 类证据评估后按星级（0-6★）分级并署名给人类作者。提供 gaia CLI（init/scan/push/fuse/appraise 等子命令）与交互式 TUI，支持技能融合（fuse），通过 GitHub issue 人工审核收录，并提供无需鉴权的静态 JSON API 与 agent 发现端点。维护者为个人。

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

- 9 类证据类型与 Platinum-Bronze 证据分级体系
- 0-6★ 星级排名与技能树结构
- gaia fuse 将两个技能融合为新技能
- 静态只读 JSON API 与 agent 发现端点

## 适用场景

- 把我自己编写的 agent 技能提交上去获得验证与署名
- 通过 API 以编程方式浏览和抓取已收录的技能
- 在终端 TUI 里搜索并安装社区技能

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: Gaia is not a marketplace of skills, or an installer of some sorts. What we do is we verify your skill, check its ca
> L34: **Keywords:** AI Agent Skill registry • Evidence-Backed Skill Graph • Capability Graph • Model Context Protocol • A
> L117: > **Public Trust Ledger:** The Trust Ledger ranks every named skill by computed Trust Magnitude — see `docs/trust/

## 星数曲线

```mermaid
xychart-beta
    title "gaia-research/gaia-skill-tree 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-21"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-21 23 → 2026-12-21 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f961d7212a0c` · [字段定义](../../DATASET.md)*
