# Nitjsefnie/Overflow

⭐ 239 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Nitjsefnie/Overflow) · [官网](https://overflow.nitjsefni.eu) · 个人维护

**开源贡献者的互助记账平台：用剩余 LLM 订阅额度换工时**

Overflow 是一个共享账本式协调平台：拥有 LLM 订阅的人替他人仓库完成 issue 赚取积分，再花积分请他人处理自己的积压工作，全程不涉及金钱与代币。机制上由仓库赞助者给 issue 定价标签、贡献者 /claim 认领并以 PR 关闭、合并后 15 分钟窗口内结算积分；账户从 0 分起步，附防滥用规则与审计机制。注册仓库通过 GitHub OAuth/App 安装 webhook，支持 GitLab 项目接入。许可为 MITNC-1.1（source-available，排除特定 AI 实验室）。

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

- 互助积分账本：为他人 issue 工作赚取积分、支付自己仓库的工作
- 赞助者定价、PR 合并结算，15 分钟时间窗口与标签/评论校验
- 每个结算记录标签事件、评论、合并提交与 diff 指纹，可由 GitHub 复现
- 支持 GitHub 为主、GitLab 注册，并提供 MCP 端点供 agent 接入

## 适用场景

- 我有剩余 LLM 订阅额度，想替别人修 issue 攒积分
- 我的仓库积压了没人修的 issue，想请社区用积分方式认领
- 自托管 Overflow 实例并了解部署与运营流程

## 场景标签

 · 领域:开发者工具/开源协作

## 证据(README 行号)

> L7: **Let your spare weeks pay for the dry ones.** Overflow is a shared ledger for open-source work, for people and smal
> L58: - API.md — API tokens, programmatic registration and catalog changes with every error message, the ledger read endp
> L67: Licensed under MITNC-1.1 (MIT + No Capture). It gives the MIT permissions to everyone except the AI labs its sectio

## 星数曲线

```mermaid
xychart-beta
    title "Nitjsefnie/Overflow 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 178 --> 242
    line [183, 184, 185, 197, 202, 206, 208, 210, 212, 218, 219, 223, 225, 226, 228, 229, 230, 233, 237, 237]
```

2026-12-04 183 → 2027-01-02 237（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `43773dcab576` · [字段定义](../../DATASET.md)*
