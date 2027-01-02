# mrtransition/poteto-method

⭐ 10 · MIT · 推送 2026-12-09 · [GitHub](https://github.com/mrtransition/poteto-method) · 个人维护 · 中文 README

**给 AI 协作开发者的提示词与验收纪律方法包（DSH Skill）**

整理自 Lauren Tan 公开帖子的 AI 协作方法论，以 DeepSeek Harness Skill 目录形式提供，按「开口→派活→验收→沉淀」四阶段组织为 SKILL.md 总纲加六个 reference 文件，含需求复述、离谱提示词配方、实证证据表、对抗式验收与经验沉淀等可复制提示词库（P1–P15）。安装方式为 git clone 到 skills 目录，DSH 热加载；无 DSH 时可把 Markdown 正文贴入其他 agent 的规则文件。不适用于目标未定或不可回退的生产变更场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按阶段组织的提示词库 P1–P15，中英对照可直接复制
- 验收纪律要求实证证据：跑 benchmark、真实用户路径 checklist、附运行实锤
- 入口 SKILL.md 只放判断与路由，细节按需从 references 加载以控制 token 占用
- 兼容 Claude Code / Codex / Cursor 等无 DSH 的使用方式

## 适用场景

- 给 agent 派活前把需求说清，避免表面微调式产出
- 对 AI 改动做验收与对抗式审查
- 把踩过的坑沉淀成可复用的 SKILL.md

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 「土豆姐」Lauren Tan 的 AI 协作方法包 —— 一个可直接安装的 DeepSeek Harness (DSH) Skill。
> L9: 一份按真实工作顺序组织的方法包：**开口 → 派活 → 验收 → 沉淀**。跳过任何一段，都会在后面以返工的形式补回来。

## 星数曲线

```mermaid
xychart-beta
    title "mrtransition/poteto-method 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 5, 6, 8, 10, 10]
```

2026-12-25 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `41432acadb11` · [字段定义](../../DATASET.md)*
