# 100yenadmin/hermes-personal-assistant

⭐ 407 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/100yenadmin/hermes-personal-assistant) · 个人维护

**Hermes agent 的个人事务插件：填表到最后一键等确认**

面向 Hermes 平台的插件（要求 Hermes >= 0.21.1），在 agent 之上叠加一层持久化个人事务能力：跨会话保存行程、承诺、凭证与对账状态，动作具备重放安全与精确授权（exact-action authorization），在真实网站上检索并填写表单，停在最终提交按钮前向用户出示审批包（地点、时间、价格、取消条款及证据）。覆盖日历、收件箱、家务、购物、旅行等领域工作流。README 明确列出未验证能力：尚未完成真实预订、电话为模拟、部分事务仅在实验室环境验证。通过 hermes plugins install 一行命令安装，无需 API key 即可启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实站点填表后停在最终按钮，出示含证据的审批包等待确认
- 精确动作授权：将一次工具调用绑定到完整参数与可信运行时身份
- SQLite 账本保存动作身份、来源版本、收据与对账状态，跨重启延续
- 安全默认：安装后不启用任何供应商动作、提醒或 Daily Ops

## 适用场景

- 让 agent 在订餐/订票网站上完成检索与填表，最后人工确认提交
- 跨会话跟进行程、承诺与未完成事务并提示过期项
- 为日历、收件箱、购物等日常事务建立持久化工作流

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Hermes >= 0.21.1
> L31: Personal Assistant is a persistent personal-operations layer for Hermes. It helps
> L141: **Tools.** `pa` (ledger operations), `pa_desk` (commitments and follow-ups), `pa_call` (call cards, an offline bri

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-personal-assistant 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 448
    line [8, 10, 160, 159, 160, 224, 406, 408, 407, 406, 407, 407]
```

2026-11-24 8 → 2026-12-23 407（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bf390eaad333` · [字段定义](../../DATASET.md)*
