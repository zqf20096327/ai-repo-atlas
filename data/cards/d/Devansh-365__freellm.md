# Devansh-365/freellm

⭐ 88 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Devansh-365/freellm) · [官网](https://freellms.vercel.app) · 个人维护

**聚合 5 家免费 LLM 提供方的 OpenAI 兼容网关**

TypeScript 实现的 OpenAI 兼容 API 网关，把 Groq、Gemini、NVIDIA NIM、Cloudflare Workers AI 与本地 Ollama 的免费额度汇入统一端点；某家限流或宕机时自动故障转移到下一家，附带熔断器、多 key 轮换、响应缓存、令牌预算跟踪与实时仪表盘。提供 free/free-fast/free-smart 三个元模型策略，也支持直连具体模型。可 Docker 运行、源码运行或一键部署到 Railway/Render。面向不想为测试调用付费的个人开发者与侧项目作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI SDK 改 base URL 即可接入，兼容任一 OpenAI 客户端
- 自动故障转移、熔断器与多 key 轮换（每 key 独立冷却）
- 响应缓存：相同提示约 23ms 返回且不消耗配额
- 虚拟子密钥、按用户限流与浏览器短期 HMAC 令牌

## 适用场景

- 用免费额度跑通原型与提示词迭代，不绑卡
- 把网关暴露给自己应用的终端用户并做按用户限流
- 在静态站点嵌入聊天机器人而无需自建鉴权后端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: FreeLLM is an OpenAI-compatible gateway that routes across Groq, Gemini, NVIDIA NIM, Cloudflare Workers AI, and Oll
> L50: - **Drop-in OpenAI SDK.** Swap your base URL. Keep your code.
> L108: API runs on `http://localhost:3000`. Dashboard on `http://localhost:5173`.

## 星数曲线

```mermaid
xychart-beta
    title "Devansh-365/freellm 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 64 --> 90
    line [66, 71, 72, 73, 75, 78, 79, 80, 82, 84, 86, 87, 88]
```

2026-11-07 66 → 2026-12-07 88（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d64426a0391c` · [字段定义](../../DATASET.md)*
