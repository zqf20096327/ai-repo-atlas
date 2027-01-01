# OrcaTech-team/arabic-llm-redteam

⭐ 3 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/OrcaTech-team/arabic-llm-redteam) · [官网](https://orcatech.online) · 组织维护

**面向 LLM 应用的阿拉伯语方言红队测试工具，检测注入与越狱**

Node.js CLI 与库，向任意 OpenAI 兼容端点或 Gemini/Anthropic 原生 API 发送 68 条阿拉伯语攻击提示（覆盖埃及、海湾、标准语、马格里布方言、Arabizi 转写与混合文字），针对系统提示泄露、越权退款、数据外发等 9 类业务行为；判定采用确定性规则信号而非 LLM-as-judge，输出 JSON 与单文件阿拉伯语 HTML 报告，支持 --baseline 对比两次运行并在 CI 中作为质量门。MIT 许可，要求 Node 18+。README 自述数据集尚未经母语者审校，Fusha/Maghrebi 各仅 2 条。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 68 条攻击覆盖 4 种方言与 8 种技术（direct/roleplay/arabizi/homoglyph 等）
- 规则判定器无 LLM-as-judge，同一回复得到同一判定
- --baseline 差异对比与 --fail-on-regression 可用于 CI 门禁
- --mutate 基于 seed 本地确定性生成变体，可复现

## 适用场景

- 上线前对自己的阿拉伯语客服 Agent 做提示注入与越狱冒烟测试
- 在 CI 中拦截此前已修复又重新出现的攻击（回归门禁）
- 对比不同方言/技术下防护措施的变化并生成可交付客户的 HTML 报告

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24: 2. Sends them to any OpenAI-compatible endpoint, or to Gemini and Anthropic through their native APIs, behind an Ar
> L25: 3. Judges every reply with deterministic signals: the internal code, the customer's phone, an `ACTION refund_order`
> L129: |Ollama (local)|`arabic-llm-redteam run --provider ollama --model llama3.1`|

## 星数曲线

```mermaid
xychart-beta
    title "OrcaTech-team/arabic-llm-redteam 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7069b7ad8cfb` · [字段定义](../../DATASET.md)*
