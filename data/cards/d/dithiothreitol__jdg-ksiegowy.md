# dithiothreitol/jdg-ksiegowy

⭐ 17 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dithiothreitol/jdg-ksiegowy) · 个人维护

**波兰个体经营者的自托管 AI 会计助手：开票、KSeF、JPK、ZUS**

面向波兰个体经营（JDG）的自托管会计助手，覆盖发票生成与 KSeF 2.0 提交、费用登记与 OCR、JPK_V7M/JPK_EWP 生成与税务总局网关提交、ZUS 缴费与 PIT-28。通过 OpenClaw 网关接入 WhatsApp/Telegram/Slack 对话，本地默认使用 Ollama（qwen3.5、pixtral:12b），可选 Claude API 回退。所有税务计算用 Decimal 确定性代码完成，LLM 仅负责意图识别与文档字段抽取；不可逆操作采用两阶段人工确认。部分功能（cron 提醒、推送告警）仅有文档未接线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发票生成 FA(3) XML 并支持 KSeF 在线会话提交与 UPO 获取（TEST 沙箱验证）
- 本地视觉模型 OCR 采购发票，配合 NIP 校验等确定性检查拦截错误读取
- 34 个工具的 MCP 服务器，同一插件可在 OpenClaw/Claude Code/Codex 使用
- 不可逆命令两阶段确认，模型无法代替用户批准

## 适用场景

- 用自然语言开具发票并上传 KSeF
- 扫描采购发票自动入账并抵扣进项 VAT
- 按月计算 ryczalt、ZUS 与 VAT 并生成 JPK 申报文件

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Open-source AI accounting assistant for Polish sole proprietorships (JDG)
> L37: **JDG Ksiegowy replaces the core of that workflow** &mdash; self-hosted, AI-first, chat-native, on Ollama (free) or
> L231: JDG Ksiegowy is **model-agnostic**. The AI handles natural-language intent and document understanding; all tax mat

## 星数曲线

```mermaid
xychart-beta
    title "dithiothreitol/jdg-ksiegowy 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-14", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-03 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6f9298040bec` · [字段定义](../../DATASET.md)*
