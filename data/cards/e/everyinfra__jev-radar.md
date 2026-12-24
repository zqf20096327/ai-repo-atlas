# everyinfra/jev-radar

⭐ 44 · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/everyinfra/jev-radar) · [官网](https://radar.everyinfra.com) · 组织维护 · 中文 README

**Jev 生态项目的置信度分级追踪注册表（双语）**

本仓库是对 Jev（TypeSafe AI 的 System One 判断模型）生态的独立追踪注册表：自动化巡检 GitHub、X 与五个社区目录收集候选项目，逐条核对一手出处并按 A/B/C 三级标注置信度与方法，形成 4,535 条条目的案例集（CASEBOOK.md）与机器可读注册表（data/projects.json）。附 Jev API 接入攻略和可放入 SKILL.md 兼容 agent 的每日简报技能。2026-12-14 最后一次扫描后停止更新，注册表数据保留。维护方为 EveryInfra，声明与 TypeSafe AI 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4,535 条条目按 A/B/C 三级置信度分级，含 verification 块
- 机器可读注册表 data/projects.json（统一 schema）
- 提供 SKILL.md 格式的每日简报技能与无 agent 脚本版
- 记录失败案例与作者自报数字的局限（置信度≠正确性）

## 适用场景

- 了解 Jev 生态里大家实际在构建什么
- 为 agent 安全、上下文压缩、模型路由等场景找参考实现
- 按置信度分级筛选可核验的项目条目

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: Jev Radar — A confidence-graded tracker of the Jev ecosystem, every entry traced to its source
> L32: Four days after launch, the Jev ecosystem crossed **1,000 repositories** within five days (21,600+ stars at day 4).
> L85: |`data/projects.json`|Machine-readable registry: uniform schema incl. `verification {tier, method, confidence}`|

## 星数曲线

```mermaid
xychart-beta
    title "everyinfra/jev-radar 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-15", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 39 --> 45
    line [40, 41, 43, 44, 44]
```

2026-11-25 40 → 2026-12-24 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0c80015c222a` · [字段定义](../../DATASET.md)*
