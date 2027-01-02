# 0x4ymn/PROJECT-VATES

⭐ 9 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/0x4ymn/PROJECT-VATES) · 个人维护

**给漏洞赏金猎人的可复现狩猎装备：知识库+工具+技能**

一个可复现的 bug-bounty 狩猎装备集，一条命令即可在新机器上部署。包含：1,447 个可语义检索的知识库分块（46 条提炼技术、6 条研究型漏洞链、445 篇索引研究文章）、带范围控制与全机限速的 HTTP 发送工具、121 个 Claude Code 技能与 57 个斜杠命令、八页方法论文档，以及学习循环（vates learn 将狩猎经验沉淀为知识库条目）。强调授权边界由代码强制、参与数据不入库、猎前须阅读项目 AI 政策。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,447 分块语义检索知识库，CPU-only、无需 API key
- 121 个 Claude Code 技能（hunt-* 按漏洞类别组织）与 57 个斜杠命令
- 范围哨兵与密钥槽以 Claude Code hooks 形式强制执行
- 全机共享 flock 限速器与工具自检目录

## 适用场景

- 为授权赏金项目搭建带知识库与限速的狩猎环境
- 把实战教训固化为可检索的技术条目
- 按漏洞类别调用 hunt-* 技能执行方法论流程

## 场景标签

`RAG` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L5:  A complete, reproducible bug-bounty rig: knowledge base, tooling, skills and
> L25: |**Knowledge base**|1,447 searchable chunks. 46 distilled techniques (each with signals, pitfalls and the gap betwe
> L27: |**Skills**|121 Claude Code skills — `hunt-*` per vulnerability class, methodology, OSINT, reporting — plus 57 slas

## 星数曲线

```mermaid
xychart-beta
    title "0x4ymn/PROJECT-VATES 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 10
    line [7, 8, 9, 9]
```

2026-12-28 7 → 2027-01-02 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `77bde18b0c80` · [字段定义](../../DATASET.md)*
