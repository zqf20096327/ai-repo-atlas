# everyinfra/jev-radar

⭐ 40 · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/everyinfra/jev-radar) · [官网](https://radar.everyinfra.com) · 组织维护 · 中文 README

**Jev 模型生态的置信度分级追踪注册表：3807 条带出处的条目**

由 EveryInfra 维护的 Jev（TypeSafe AI 的 System One 决策模型）生态追踪仓库：自动化扫描 GitHub、X 及多个社区目录站收集候选，每条案例核对一手出处后按 A/B/C 三级置信度定级，形成 3,807 条注册表（projects.json，含 verification 块）与 14 章节的 CASEBOOK.md 案例集。附带 API 接入攻略文档和一个可装进 SKILL.md 兼容 agent 的每日简报 skill。维护方披露为 EveryInfra，声明与 TypeSafe AI 无关联。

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

- 3,807 条置信度分级条目（A 2888 · B 919），每条溯源到一手出处
- 每日扫描提交机制，数据以 projects.json 机器可读 schema 发布
- 文档记录已知失效场景：置信度与正确性不一致、输入顺序敏感性、加速假 demo 识别
- 提供 SKILL.md 格式的每日简报 skill 与纯脚本版本

## 适用场景

- 调研 Jev 生态里有哪些项目及其可信度分级
- 为 agent 定时拉取生态动态简报
- 查找 Jev API 的接入与免排队渠道

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L34: Every case here was verified against a primary source — a repository we opened, a live demo we hit, or the author's
> L85: |`data/projects.json`|Machine-readable registry: uniform schema incl. `verification {tier, method, confidence}`|

## 星数曲线

```mermaid
xychart-beta
    title "everyinfra/jev-radar 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-23", "2026-12-07"]
    y-axis "stars" 34 --> 41
    line [35, 37, 39, 40, 40]
```

2026-11-07 35 → 2026-12-07 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2435a6dc3e6c` · [字段定义](../../DATASET.md)*
