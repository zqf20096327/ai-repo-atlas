# syuchua/erebus

⭐ 5 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/syuchua/erebus) · 个人维护

**运行在 Cloudflare 边缘的零 VPS 个人 Agent**

Erebus 是部署在 Cloudflare Workers 与 SQLite Durable Objects 上的自主个人 Agent，核心为 Zig 构建的 zpi-core.wasm（~143 KiB gzip），支持分片 DO 运行、休眠唤醒、BM25+语义混合记忆检索、邮件收件箱、Telegram/Web PWA 双端交互与双向 MCP。依赖 Cloudflare 免费额度（Workers AI 的 Whisper 转写与 BGE-M3 嵌入、Email Routing、Browser Run、AI Gateway）。本地开发需 Node.js 22.18+ 与 Zig 0.17.0，部署通过 CLI 或 GitHub Actions 一键完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- zpi-core.wasm 内核 <5ms 启动，休眠态近零成本
- 双向 MCP：可挂载本地机器（Tailscale/Tunnel），也可被 Gemini/Claude/ChatGPT 查询
- Workers AI 提供 Whisper 语音转写与 BGE-M3 混合记忆检索
- Outbound/Inbound 推送与 GitHub Webhook 事件触发

## 适用场景

- 在 Cloudflare 免费额度上托管一个长期在线的个人 Agent
- 通过 Telegram 或网页与 Agent 对话并接收告警推送
- 让云端 Agent 通过 MCP 桥接操作我本地的工具与文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: > **Zero-VPS Autonomous Personal Agent on the Edge.**
> L12: Erebus lives inside isolated per-shard **Cloudflare Durable Objects** (`primary`, `work`, `research`, or any custom
> L17:  - **Workers AI (`AI` binding)**: Uses free Neurons strictly where Workers AI excels — `@cf/openai/whisper-large-v3

## 星数曲线

```mermaid
xychart-beta
    title "syuchua/erebus 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-23 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7fcae2e7b887` · [字段定义](../../DATASET.md)*
