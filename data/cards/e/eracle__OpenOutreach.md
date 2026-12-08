# eracle/OpenOutreach

⭐ 3,980 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/eracle/OpenOutreach) · [官网](https://openoutreach.app) · 个人维护

**自助托管的 B2B 获客 AI agent：描述产品即自动寻找、解释并邮件触达潜在客户**

一个自托管的命令行工具，用户输入产品描述与目标市场，工具从授权数据源检索匹配候选人，用 LLM 按推断的 ICP 逐人判定并写出入选理由，再从用户自己的邮箱发送开场邮件。管线为 discover→qualify→gate→resolve→write→send，付费的邮箱解析步骤由置信度门控配额。由三个包组成：发现/甄别的 OpenOutFind、发信的 OpenOutSend、以及提供向导与单一命令的编排器 OpenOutreach。无浏览器、无社交账号、无爬取。输出 CSV 兼容 Instantly/Smartlead 导入格式。运营依赖 LLM API key、BetterContact key、产品描述和 SMTP 邮箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 逐个候选判定 ICP 匹配并以文字写出入选理由
- 置信度门控配额付费邮箱解析，检索免费
- CSV 输出列名兼容 Instantly/Smartlead 免映射导入
- 自带 Claude Code 插件与通用 SKILL.md，可被任意 agent 调用

## 适用场景

- B2B 团队自动发现符合 ICP 的潜客并发送冷邮件
- 为营销线索数据库自动化生成带理由的甄别清单
- 通过 agent 会话中直接拉取线索并导出到邮件序列工具

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: OpenOutreach is a **self-hosted, open-source lead finder that qualifies for you — and then writes
> L216: 4. **An LLM qualifies each candidate** against your ICP and **writes down why**. A Gaussian Process
> L73: ## 🤖 Use it from Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "eracle/OpenOutreach 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3514 --> 4007
    line [3555, 3597, 3646, 3673, 3686, 3703, 3720, 3739, 3748, 3764, 3773, 3798, 3807, 3813, 3825, 3844, 3850, 3857, 3871, 3884, 3902, 3919, 3934, 3942, 3954, 3966, 3966]
```

2026-11-08 3,555 → 2026-12-08 3,966（+411）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e7ee492aa61e` · [字段定义](../../DATASET.md)*
