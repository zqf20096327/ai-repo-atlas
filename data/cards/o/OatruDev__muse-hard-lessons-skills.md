# OatruDev/muse-hard-lessons-skills

⭐ 26 · MIT · 推送 2027-01-01 · [GitHub](https://github.com/OatruDev/muse-hard-lessons-skills) · 个人维护

**面向 Muse 助手的 11 个实战教训型 agent 技能文档集**

由真实 agent 失败案例沉淀出的 SKILL.md 技能合集：每个技能对应一次 AI 助手犯过的具体错误（虚假工具声明、误耗付费额度、无效优惠券引用、邮件遗漏、诱导式交叉验证、行程范围虚报等），以规则形式写成可复制的文档。仓库刻意不支持自动安装，要求用户自行阅读后把文件夹复制到 Muse 自定义技能目录。仓库声明为持续更新的活文档，附变更日志，MIT 许可。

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

- 11 个 SKILL.md 技能文档，每个源自并防止一类真实失败
- 第三方工具声明审计与技能引入安全评估协议
- 双模型独立交叉验证与评分规则（含锚点与硬上限）
- 明确拒绝自动安装模式，需人工复制技能文件夹

## 适用场景

- 为 Muse 自定义技能目录补充防错规则
- 让 agent 在安装第三方工具前做声明审计
- 约束 agent 的付费额度使用与行程规划范围声明
- 给学习类 agent 建立防题目泄漏的评估纪律

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Battle-tested Muse skills born from real agent failures: tool-claim audits, credit guardrails, coupon eligibility, h
> L9: Most agent skills are written from theory. These were written from **corrections** — each one exists because an AI a
> L44: 2. Copy the skill's folder into your Muse custom skills directory (`~/workspace/custom-skills/`).

## 星数曲线

```mermaid
xychart-beta
    title "OatruDev/muse-hard-lessons-skills 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 23
    line [3, 19, 21, 22, 22]
```

2026-12-27 3 → 2027-01-02 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `09b60d47f73a` · [字段定义](../../DATASET.md)*
