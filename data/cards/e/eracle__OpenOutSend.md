# eracle/OpenOutSend

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/eracle/OpenOutSend) · [官网](https://openoutreach.app) · 个人维护

**B2B 冷邮件发送器：读入线索、按节奏发送并答复回信**

OpenOutreach 的发送半边：从 stdin 读取 JSON Lines 格式的合格线索，存入自有 SQLite/Postgres 存储，由 cron 或单次运行按发送窗口、每日上限与间隔时钟逐批发送。模型按联系人完整往来历史撰写每封邮件，事实清单经两次调用抽取与调和；回复优先读取，回信人可被自动归入线程并由模型答复。--agent-draft 可把撰写交还外部 LLM 调用方。每封邮件固定追加署名行，Apache 2.0 许可。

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

- 管道单向设计：find 产出线索经 stdin 存入自有数据库，发送独立时钟运行
- 以 `--agent-draft` 把邮件撰写交给外部 LLM（如 Claude Code），返回 draft_pending 提示
- 联系人级完整历史作为 message_history 传给模型，事实清单抽取与调和
- 抑制列表、退订与不可投递状态在发送前拦截

## 适用场景

- 把 OpenOutFind 找到的 B2B 线索按节奏自动发冷邮件
- 开启 OUTSEND_CONVERSATIONS 后让模型自动答复潜在客户回信
- 多产品线各自独立发信但共享退订抑制列表

## 场景标签

 · 领域:销售/营销自动化

## 证据(README 行号)

> L7: The **sending half** of OpenOutreach. OpenOutFind finds and
> L91: **`outsend send --agent-draft` opts the opener and every later sequence step out of `AI_MODEL`**, for a
> L146: their own messages ("team of 40", "budget lands next quarter"). Before the model writes to someone,

## 星数曲线

```mermaid
xychart-beta
    title "eracle/OpenOutSend 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-19"]
    y-axis "stars" 19 --> 26
    line [20, 21, 22, 23, 24, 25, 25]
```

2026-11-20 20 → 2026-12-19 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2da100c61ee9` · [字段定义](../../DATASET.md)*
