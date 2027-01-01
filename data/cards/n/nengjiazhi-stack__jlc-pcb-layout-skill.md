# nengjiazhi-stack/jlc-pcb-layout-skill

⭐ 18 · Python · MIT · 推送 2026-10-21 · [GitHub](https://github.com/nengjiazhi-stack/jlc-pcb-layout-skill) · 个人维护 · 中文 README

**给 AI Agent 用的嘉立创EDA专业版 PCB Layout 规范技能包**

以 Codex/WorkBuddy 等 Agent 宿主技能（Skill）形式发布的硬件设计规范包：覆盖从客户需求生成原理图网表，到 PCB 布局、走线与投板自检的流程。内置 15 个电路功能块、23 条 ERC 规则、44 条 PCB DRC/DFM 规则与载流线宽/间距/过孔/阻抗等数值库，通过 schem.py/plan.py/check.py 等纯标准库脚本强制门禁（缺料号即拒绝落笔、UNKNOWN 不算通过）。落笔层依赖嘉立创EDA专业版及其 CLI，为可选；不装 CLI 仍可算数值、出网表、跑 ERC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个功能块 + 5 颗芯片引脚实例 + 23 条 ERC 的原理图规范层
- 44 条 DRC/DFM/块级/冗余走线规则，含过程对账抓叠线
- P0-P6 硬约束摆放顺序与三道落笔门禁（脚本返回码强制）
- 纯 Python 标准库，无需 pip 安装依赖

## 适用场景

- 让 Codex 类 Agent 按规范从需求描述直接产出可投板的 PCB 设计
- 查询 3A 电流在 1oz 铜上的线宽等工艺数值，避免凭记忆报数
- 对网表跑 ERC 与 DRC 自检后再投板
- 为立创商城下单前核验器件料号与选型完整性

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: 给 AI 用的**嘉立创EDA 专业版**硬件设计技能：从一句客户需求出发做原理图，再从网表一路做到可投板的 PCB Layout。
> L7: 面向 Codex / WorkBuddy 等 Agent 宿主。装上之后说「客户要个 4 路继电器控制板，24V 供电，带 485」或者「3A 电流在 1oz 铜上要多少线宽」，它会去跑脚本出网表、查规范数值、生成坐标计划、跑检查器
> L20: |规则库|15 个功能块 + 5 颗芯片实例 + 23 条 ERC|6 套企业规范 + 44 条 DRC/DFM/块级/冗余/对账规则|

## 星数曲线

```mermaid
xychart-beta
    title "nengjiazhi-stack/jlc-pcb-layout-skill 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 19
    line [3, 4, 10, 11, 12, 13, 15, 18]
```

2026-12-02 3 → 2027-01-01 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 low · 依据 README sha `a3b20815fdd6` · [字段定义](../../DATASET.md)*
