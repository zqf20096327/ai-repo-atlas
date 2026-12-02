# Shaivpidadi/FreeRideV3

⭐ 57 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Shaivpidadi/FreeRideV3) · [官网](https://free-ride.xyz) · 个人维护

**聚合免费 LLM 额度的本地 OpenAI 兼容网关，自动故障转移**

本地运行的 OpenAI 兼容网关，将请求路由到 OpenRouter、Google Gemini、Groq、NVIDIA NIM、Cloudflare Workers AI 等免费额度服务及用户自建 Ollama，单个服务限流或出错时在同一响应内自动切换。支持 Anthropic、OpenAI Responses、Gemini 等多种线协议与 embeddings；提供 freeride CLI 完成 init/serve/daemon 管理与密钥本地存储，可包装 Claude Code/Codex/Gemini CLI 或绑定 fx、Aider 等工具。pip 与 shell 脚本安装，支持 macOS/Linux/Windows。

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

- 本地 OpenAI 兼容端点（localhost:11343），原生支持 Anthropic/OpenAI Responses/Gemini 线协议与 /v1/embeddings
- 按 (provider, key) 健康度排序的故障转移链，含密钥轮换、模型降级与流式中途失败处理
- freeride run 可包装 Claude Code/Codex/Gemini CLI，免厂商登录
- 密钥仅存本地 ~/.freeride/.env，可启用 OVH 等匿名免钥网关

## 适用场景

- 为零成本给编码 agent 接入多家免费模型额度
- 给自有脚本/SDK 提供带自动 failover 的统一 LLM 端点
- 多家免费账号密钥轮换，避免单账号限流中断

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: FreeRide routes requests across free-tier providers — **OpenRouter, Google Gemini, Ollama Cloud, Z.ai, Groq, NVIDIA 
> L33: A local, OpenAI-compatible endpoint on `localhost:11343` that any agent, SDK, or script can point at — Aider, Conti
> L100: Every request walks a chain of **(provider, key)** pairs sorted by recent health, and each provider carries its ow

## 星数曲线

```mermaid
xychart-beta
    title "Shaivpidadi/FreeRideV3 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-27", "2026-12-02"]
    y-axis "stars" 53 --> 58
    line [54, 55, 54, 55, 56, 57, 57]
```

2026-10-30 54 → 2026-12-02 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `81e8db36c448` · [字段定义](../../DATASET.md)*
