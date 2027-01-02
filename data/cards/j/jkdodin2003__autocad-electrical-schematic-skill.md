# jkdodin2003/autocad-electrical-schematic-skill

⭐ 9 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jkdodin2003/autocad-electrical-schematic-skill) · 个人维护 · 中文 README

**让 AI Agent 无头自动化出 AutoCAD 电气图纸的技能包**

以 SKILL.md 形式交付的 AutoCAD/ACADE 无头制图技能：通过 accoreconsole.exe 无头引擎与 7 个 Python 脚本，覆盖原理图新建（GB2/IEC-60617 官方符号块）、Excel/CSV 设备清单改图、ezdxf 转 TrustedDWG 固化三条轨道，并内置四道门控审计（AUDIT 碰撞、WDP 校验、语义 diff、净包检查）。强制使用官方符号库与原厂图块，禁止散线手绘元器件。面向电气工程师与工控集成商，需本机装有 AutoCAD/ACADE 2020–2027+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三轨架构：新建原理图、客户清单改图、ezdxf 固化 TrustedDWG
- 四道门控审计：AUDIT 碰撞、check-wdp、语义 diff、净包检查
- 强制 GB2/IEC-60617 官方符号与原厂 CAD 图块，禁止散线假器件
- 默认输出 DWG 2007 (AC1021)，兼容天正/浩辰/中望

## 适用场景

- 让 Claude Code/Cursor 等 Agent 自动生成 PLC/电机控制电气原理图
- 批量改造客户老图并清理残留对象
- 输出控制柜安装板与门板开孔图
- DWG 降版本保存并出原生矢量 PDF 交付包

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: > 让 **Claude Code / Codex / Antigravity / Cursor / DeepSeek Harness** 稳定产出「**官方 GB2 / IEC-60617 标准符号库 & 官网原厂 2D 图块（严
> L28: **本 Skill (`autocad-electrical-schematic-skill`) 把 20+ 真实工业电气 CAD 项目的踩坑经验、无头 `accoreconsole.exe` 引擎、三轨自动化脚本与四道硬门控全部
> L63: |`scripts/doctor.py`|开工体检|一键探测本机 `accoreconsole.exe`、年份、语言包、`GB2`/`IEC-60617` 符号库、`ACE_GB_*.dwt` 样板、Python 与 `.NET`

## 星数曲线

```mermaid
xychart-beta
    title "jkdodin2003/autocad-electrical-schematic-skill 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 5, 9, 9]
```

2026-12-28 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6155d1288a62` · [字段定义](../../DATASET.md)*
