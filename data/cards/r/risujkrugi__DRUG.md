# risujkrugi/DRUG

⭐ 4 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/risujkrugi/DRUG) · 个人维护 · 中文 README

**Telegram 客服机器人：仅按规则回答，拿不准就转人工**

面向 Telegram 商家客服场景的 Python 机器人：每条消息经过滤、主题路由、规则检索、草稿生成、双重检查五个步骤，价格/日期/承诺由代码校验后再经第二家模型复核，违规草稿重写。规则与话术在 kb/policy.json 与 prompts/ 中配置，订单查询经 MCP 工具进行且敏感字段不送入模型；全部模型失败或无法解答时提供转人工按钮（通知 ADMIN_IDS）。需 Python 3.12+，同时支持 Anthropic 与 OpenAI 两种 API 格式的网关，本地 SQLite 存缓存，单实例运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五步回答流水线：代码校验 + 异构第二模型复核，违规草稿重写
- 订单查询经 MCP 工具，姓名/电话/评论不进入模型上下文
- 多模型路由与故障切换，全部失败时提示并转人工
- 离线 CLI 可预演某问题会命中哪些规则与工具，无需密钥

## 适用场景

- 给电商店铺接一个只按既定政策回复的 Telegram 客服
- 让折扣/退款类请求不被话术绕过，敏感信息不进模型
- 无法回答的问题自动汇总给管理员人工跟进

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L9: A support assistant for Telegram that answers only from your rules. If the rules don't cover a question, it says so 
> L21: Every message goes through five steps. Prices, dates and promises in the draft are checked by code first, then by a
> L53: You need a Telegram bot token and an API gateway that accepts both the Anthropic format (`/v1/messages`) and the Op

## 星数曲线

```mermaid
xychart-beta
    title "risujkrugi/DRUG 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1c985099581` · [字段定义](../../DATASET.md)*
