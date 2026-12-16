# oneshot-agent/oneshot-gtm

⭐ 544 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/oneshot-agent/oneshot-gtm) · [官网](https://oneshot-gtm.com) · 组织维护

**给技术创始人的 GTM 外联 agent，含 CLI 与本地仪表盘**

面向尚无规模的外联场景：从公开信号（发布、融资、GitHub star、招聘等）发现潜在客户，按 ICP 门控筛选，用户批准后由 LLM 依据研究与产品简介生成个性化开场消息，用户逐条或批量发送，后续按 cadence 跟进直至收到回复。本地运行：CLI + 本地 dashboard，状态存于 SQLite ledger；动作（研究、enrichment、邮件、LinkedIn、SMS、语音、实体信）经 OneShot 按调用计费并出具签名回执，LLM key 由用户自带。内置发送限额（新邮箱每天 10 封渐增至 50）与机器文风 lint。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行：CLI + 127.0.0.1 dashboard，单一 SQLite ledger 为状态源
- 按调用计费并生成签名回执，记录每次回复的花费
- ICP 门控 + 人工批准队列，批准不直接发送
- 代码内置限制：新邮箱日发量从 10 渐增至 50，草稿过机器文风 lint

## 适用场景

- 从公开信号里筛选符合 ICP 的潜在客户并人工批准
- 为自己的产品生成个性化冷启动外联邮件与 LinkedIn 消息
- 在产品市场契合前控制外联发送节奏与预算

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Outbound for founders who have not earned scale yet. It finds people, you approve them, it writes, you send.
> L20: - Each message opens with an offer specific to their firm, written from research and your product brief, in your vo
> L25: It runs on your machine: a CLI and a local dashboard over one SQLite ledger. OneShot supplies the actions (research

## 星数曲线

```mermaid
xychart-beta
    title "oneshot-agent/oneshot-gtm 星数(近 13 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 535 --> 592
    line [587, 588, 552, 546, 544, 542, 541, 542, 539, 541, 540, 543, 544]
```

2026-11-17 587 → 2026-12-16 544（-43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `d451ec086564` · [字段定义](../../DATASET.md)*
