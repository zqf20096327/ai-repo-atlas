# rameezimdad/wa-ai-reply-chrome-extension

⭐ 4 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/rameezimdad/wa-ai-reply-chrome-extension) · [官网](https://rameezscripts.com/wa-ai-reply.php) · 个人维护

**为 WhatsApp Web 商家起草 AI 回复的 Chrome 扩展**

开源 Chrome 扩展（Manifest V3，纯 JavaScript，无构建步骤，无自有服务器），面向在 WhatsApp Web 上与客户沟通的商家：读取客户消息后，基于用户自己的业务信息、价格与政策，用用户自选的 AI（ChatGPT/Claude/Gemini/Grok，需自备 API key）起草回复，回复须经用户确认发送，可编辑或跳过；需要人工介入时暂停该会话并提醒。另支持订单记录、预约、线索筛选、语音与图片读取、付款截图核对、客户备注及 Google Sheet 备份（需自行配置 Google OAuth）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 AI 引擎可选（ChatGPT/Claude/Gemini/Grok），使用用户自己的 API key
- 回复须用户确认后发送，可编辑或跳过；需人工介入时暂停并提醒
- 订单汇总、预约、线索筛选、语音/图片/付款截图读取
- 数据可备份到用户自己的 Google Sheet；无锁定许可，可改名发布自有版本

## 适用场景

- 为 WhatsApp 上的客户咨询自动起草回复
- 记录订单总额并管理预约时段
- 核对客户发来的付款截图
- 把客户资料定期备份到自己的 Google Sheet

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Free and open source Chrome extension by **Rameez Scripts**. When a customer writes to you on WhatsApp Web, it draft
> L7: - Manifest V3, plain JavaScript, no build step, no server of its own

## 星数曲线

```mermaid
xychart-beta
    title "rameezimdad/wa-ai-reply-chrome-extension 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7ad1ac731541` · [字段定义](../../DATASET.md)*
