# OatruDev/muse-hard-lessons-skills

⭐ 22 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/OatruDev/muse-hard-lessons-skills) · 个人维护

**源自真实 agent 失败案例的 Muse 技能规则集（8 个 SKILL.md）**

以 MIT 许可发布的 Muse agent 技能文本集合：每个 SKILL.md 记录一类 AI 助手实际出错场景及相应防范规则，覆盖第三方工具声明审计、付费生成额度守护、优惠券适用性核验、邮件全覆盖排查、跨模型交叉验证、行程范围界定、技能评估安全协议与间隔学习辅导评估。无代码、无安装器、不自动安装，用户需通读后手动复制文件夹到 Muse 自定义技能目录（~/workspace/custom-skills/）。仓库以持续维护方式更新。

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

- 8 个可直接复制粘贴的 SKILL.md 技能文件，无代码与安装器
- 每条技能源自真实 agent 失败案例并注明防范的错误
- 明确拒绝自动安装模式，要求用户手动复制技能文件夹
- 技能评估技能含安全审计协议与 hash pinning 沙箱深审机制

## 适用场景

- 为 Muse agent 补充防范工具误装与Cookie泄露的审计规则
- 约束 agent 在付费生成、优惠券比价等场景下的行为
- 评估外来技能/仓库的安全性与可靠性
- 改进 AI 学习辅导中的题目评估流程

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Battle-tested Muse skills born from real agent failures: tool-claim audits, credit guardrails, coupon eligibility, h
> L13: ## The skills
> L15: |Skill|The failure it prevents|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b2a6124b5d5d` · [字段定义](../../DATASET.md)*
