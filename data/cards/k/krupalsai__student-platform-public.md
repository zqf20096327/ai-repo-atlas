# krupalsai/student-platform-public

⭐ 11 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/krupalsai/student-platform-public) · [官网](https://studentplatform.dev) · 个人维护

**面向大学生的案件追踪/缴费/支持服务平台，含 WhatsApp AI 客服**

为两所高校参与诉讼案件的学生提供的在线服务平台（PWA，附 Android 封装），功能涵盖案件进展与开庭提醒、通过 Cashfree 的批次缴费与凭据核对、注册与资料管理、管理后台及站内/推送/WhatsApp 通知。支持部分由 WhatsApp 机器人承担：基于平台自身 FAQ 的 LangChain + LangGraph RAG 链生成回答，无法回答时转人工；AI 提供商按 Gemini/Groq/OpenRouter 回退，可自托管。部署于 Vercel，需自备 Supabase 项目并按序应用迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangChain + LangGraph 的 FAQ RAG 支持机器人，不可答时升级人工
- 缴费经 webhook 验证并提供收款核对
- 开庭实时状态提示、听证提醒与案件流程路线图
- Capacitor Android 封装 + PWA 安装形式

## 适用场景

- 学生跟进高校诉讼案件的进展与开庭提醒
- 在线缴纳批次费用并查询支付状态
- 通过 WhatsApp 快速获得平台常见问题解答
- 管理员管理批次、学生、通知与数据导出

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L11: Students involved in a college writ petition need three things: to know where their case stands, to pay their batch
> L15: - **Support** — a WhatsApp support bot answers common questions from the platform's own FAQ using a LangChain + Lan

## 星数曲线

```mermaid
xychart-beta
    title "krupalsai/student-platform-public 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-18 10 → 2026-12-22 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `672cfe77efd1` · [字段定义](../../DATASET.md)*
