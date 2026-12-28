# Nitjsefnie/Overflow

⭐ 230 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Nitjsefnie/Overflow) · [官网](https://overflow.nitjsefni.eu) · 个人维护

**以积分账本互换开源贡献与 LLM 订阅额度的协调系统**

Overflow 为开源维护者与贡献者提供互助记账：仓库发起人给 issue 定价，外部贡献者完成工作并以合并的关闭 PR 结算，贡献者账户记入积分、发起人扣减；积分是共享账本上的点数而非货币。通过 GitHub 登录（OAuth）、注册仓库并安装 webhook 运行，GitLab 项目经个人访问令牌链接后亦可注册。机制包括 Done when 完成判据、结算窗口、审计与防滥用发现限制。界面仅英文，采用 MITNC-1.1 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 互助积分账本：完成他人 issue 赚积分，用于自己 backlog
- Done when 判据 + 合并 PR 结算 + 15 分钟结算窗口
- 结算记录标签事件、评论、merge commit 与 diff 指纹，可从 GitHub 复现
- 提供 MCP 端点供 agent harness 使用

## 适用场景

- 用闲置的 LLM 订阅额度换取他人帮自己修 issue
- 开源维护者在精力低谷期请人处理积压工单
- 以非货币方式协调小型团队的互助开发

## 场景标签

 · 领域:开源协作/开发者工具

## 证据(README 行号)

> L7: **Let your spare weeks pay for the dry ones.** Overflow is a shared ledger for open-source work, for people and smal
> L65: Licensed under MITNC-1.1 (MIT + No Capture). It gives the MIT permissions to everyone except the AI labs its sectio

## 星数曲线

```mermaid
xychart-beta
    title "Nitjsefnie/Overflow 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 168 --> 235
    line [173, 175, 176, 180, 183, 184, 185, 197, 202, 206, 208, 210, 212, 218, 219, 223, 225, 226, 228, 229, 230, 230]
```

2026-11-29 173 → 2026-12-28 230（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7c0a4927714a` · [字段定义](../../DATASET.md)*
