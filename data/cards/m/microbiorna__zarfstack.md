# microbiorna/zarfstack

⭐ 5 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/microbiorna/zarfstack) · [官网](https://zarfstack.com) · 个人维护

**自托管的本地优先信封预算应用：复式记账+AI录入**

个人财务应用：双端离线可用的信封预算、复式分类账、信用卡分期、订阅、多币种与家庭共享预算，现金/贵金属放在 AES-256-GCM 加密的保险库中，可 PIN/生物识别解锁。AI 用于录入（文字/语音/收据照片），用户自带 API key，可选 OpenAI 系云端或 Ollama/LM Studio/LiteLLM 本地模型，余额与历史记录不发送。内置 MCP server 与 REST API（OpenAPI 3.1），Android/iPhone APK/IPA 与 Docker 服务端部署（PostgreSQL 19），支持 Unraid 模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线优先：无服务器无账户即可完整使用，连服务器后双向同步
- AI 录入自带 key：OpenAI/Gemini/Claude/OpenRouter/DeepSeek/Groq/Mistral 或本地 Ollama/LM Studio/LiteLLM
- 内置 MCP server 与 OpenAPI 3.1 REST API，token 分级权限
- AES-256-GCM 加密保险库（现金/贵金属/外币），含币种目录与实时价格

## 适用场景

- 手机离线记账，回家同步到自建服务器
- 拍收据或说一句话快速录入多笔支出
- 通过 Home Assistant/n8n 或 Claude Desktop 读写当月预算

## 场景标签

 · 领域:个人财务/自托管应用

## 证据(README 行号)

> L4:  Works offline without a server or an account. Includes a double-entry ledger, AI capture with your own key, and an 
> L20: **AI capture with your own key.** Type "yesterday groceries 45, coffee 4.50", say it, or photograph the receipt. Yo
> L22: **MCP server and REST API.** A built-in MCP server lets Claude Desktop, Cursor or Open WebUI read your month and ad

## 星数曲线

```mermaid
xychart-beta
    title "microbiorna/zarfstack 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-24 5 → 2026-12-26 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `945a3bbe3e6d` · [字段定义](../../DATASET.md)*
