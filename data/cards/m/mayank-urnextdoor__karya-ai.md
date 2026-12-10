# mayank-urnextdoor/karya-ai

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/mayank-urnextdoor/karya-ai) · 个人维护

**为印度小商家在 WhatsApp/邮件上代客沟通并需店主审批的 LLM agent**

面向印度小企业的客服消息 LLM agent：在 WhatsApp 与邮件上回答顾客、预约改期、发提醒与回访跟进。安全模型按工具声明风险分级，send/money 类调用转为待审批事项，店主可在仪表盘批准、编辑或拒绝；金额操作永不自动放行。内置 8 个业务包（诊所、餐馆、沙龙等），默认 Asia/Kolkata 时区，支持 Hinglish 退订词与夜间静默时段。提供 FastAPI+HTMX 的店主仪表盘与 CLI，离线演示脚本无需 API key。当前为 alpha（0.1.0），真实 WhatsApp/邮件连接器仅对 mock 测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按风险分级的审批机制：send/money 调用变为店主可批准/编辑/拒绝的待审项，单次使用并留审计日志
- 内置 8 个业务包（clinic/restaurant/salon/real_estate/retail/coaching/ca_firm/logistics），附英文与 Hinglish 演示脚本
- 离线可跑通全部引擎与 510 个测试，simulate --script 无需 API key
- 退订词（band karo 等）在路由前拦截，夜间静默时段与每小时外发频率限制

## 适用场景

- 小诊所让 AI 自动应答预约与费用问题，医疗问题转交医生编辑后回复
- 餐馆/沙龙自动处理订位、提醒与评价回复，促销类消息先经店主批准
- 教练/会计等机构用 CLI 或仪表盘审批付费提醒与群发通知

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: An LLM agent for small-business customer messages that asks the owner before it does anything risky.
> L94: |Approvals by risk|Every tool declares a risk (`read`, `write`, `send`, `money`) and each workflow has a tool allow
> L139: `simulate --script` replays a pack's demo offline. Set `ANTHROPIC_API_KEY` and drop

## 星数曲线

```mermaid
xychart-beta
    title "mayank-urnextdoor/karya-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `e0034f1f61da` · [字段定义](../../DATASET.md)*
