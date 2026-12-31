# aw3703/batchin-public

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/aw3703/batchin-public) · [官网](https://batchin.tech) · 个人维护

**为编码 agent 提供开源模型统一 API 网关及 SDK、收据、评测工具**

BatchIn 是一个兼容 OpenAI 与 Anthropic 协议的 API 网关，聚焦按美元计费的开源前沿模型（Kimi、MiniMax、GLM、DeepSeek、Qwen 等），现有客户端无需改写即可接入。仓库同时包含可本地、无需 API key 使用的开源工具包：JSON/工具调用修复引擎、流式竞速与本地密钥/PII 扫描守卫、Ed25519 离线签名收据签发与验证 SDK、MCP 服务器，以及零依赖的本地物理/控制评测 harness（含 pass@k、Wilson 置信区间、确定性转录哈希）。Apache-2.0 许可，单体仓形式提供 TS/Py SDK 与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 双协议兼容网关，提供 USD 计费的开源模型目录
- Ed25519 签名使用收据（VaaS）支持离线验证
- 零依赖本地评测 harness，含 OOD 边界、pass@k 与 SSE 流式
- MCP 服务器连接 IDE/desktop agent 的模型目录与收据验证

## 适用场景

- 让 Claude Code、Cursor 等编码 agent 通过统一端点调用开源模型
- 为自托管 Ollama/vLLM 网关生成可审计的签名推理收据
- 本地检测模型静默量化、替换或多步数值任务的推理回退
- 在提示词离开本机前扫描并脱敏 API key、JWT、PII 等敏感信息

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A single OpenAI- and Anthropic-compatible API gateway for coding agents and developers running open-source models 
> L15: Point any OpenAI- or Anthropic-compatible client (Claude Code, Cline, Roo Code, Cursor, OpenHands, or the standard 
> L38: You can use BatchIn's open-source agent infrastructure packages locally with **any** LLM provider (OpenAI, Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "aw3703/batchin-public 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-20", "2026-12-31"]
    y-axis "stars" 72 --> 90
    line [89, 81, 73, 73]
```

2026-12-02 89 → 2026-12-31 73（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eaacdc317359` · [字段定义](../../DATASET.md)*
