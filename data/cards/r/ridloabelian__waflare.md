# ridloabelian/waflare

⭐ 19 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ridloabelian/waflare) · [官网](https://ridlo.id/waflare) · 个人维护

**WhatsApp 商家一体化边缘 Worker：CRM 收件箱+MCP 工具+语音+AI 代理**

将 27 个开源仓库整合为单个 MIT 许可、零依赖的 Cloudflare Worker（也可在 Node.js 22+ 本地运行），覆盖 8 个模块：WhatsApp/Multi 渠道 webhook 网关与限流、32 工具双模式 MCP 服务器（Streamable HTTP JSON-RPC 2.0，支持只读锁）、自托管 CRM 与 24 小时回复窗口收件箱、多 LLM 自动故障转移的 AI 代理与 /sql、/rag 命令、Whisper 语音转录与 ElevenLabs TTS、审批门控 Cloudflare 运维，以及 Plexi E2EE 密钥透明审计。面向需要在 WhatsApp 上运营获客与客服的团队/开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 个 MCP 工具分布在 8 个模块，支持 MCP_READ_ONLY 安全锁
- 多 LLM 故转移链（Workers AI → OpenAI → OpenRouter → Groq）与按用量记账
- Whisper 语音转录 + ElevenLabs TTS 音频管线
- 自托管 CRM：共享收件箱、24h 窗口计算、STOP 退订合规与 CTWA 归因

## 适用场景

- 把 WhatsApp 客服、营销与 CRM 统一托管在 Cloudflare 边缘节点上
- 给 Claude Desktop / Cursor 等 MCP 客户端接入 WhatsApp 工具集
- 对 WhatsApp 语音留言自动转录并生成摘要回复
- 通过审批门控的聊天指令执行 Cloudflare 缓存/DNS/KV 运维

## 场景标签

`聊天机器人` `RAG` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L32: |**2. Dual-Mode MCP & Vault**|`src/mcp/server.ts`, `src/mcp/tools.ts`, `src/security/vault.ts`, `src/durable/sessio
> L34: |**4. Autonomous AI, `/sql` vs `/rag` & Vertical Skills**|`src/agents/orchestrator.ts`, `src/agents/memory.ts`, `sr
> L67: ### 3. Connect Your MCP Client (Claude Desktop / Cursor / Claude Code)

## 星数曲线

```mermaid
xychart-beta
    title "ridloabelian/waflare 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-07", "2026-12-23"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-24 17 → 2026-12-23 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fb5874b2c825` · [字段定义](../../DATASET.md)*
