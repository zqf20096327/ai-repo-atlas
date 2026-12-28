# juspay/neurolink

⭐ 183 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/juspay/neurolink) · [官网](https://neurolink.ink) · 组织维护

**TypeScript AI 应用流运行时：统一接口接入多家 LLM 提供商**

从 Juspay 生产系统抽取的 TypeScript 运行时库，把 OpenAI、Anthropic、Google、AWS、Azure、Ollama 等提供商接到同一接口上，支持 generate、stream 与校准型 decide 三种推理类型；decide 由专用决策模型（TypeSafe Jev、Laya、XOR、SubQ、Perplexity、Cloudflare Clef、OpenAI Decisions 等）产出 boolean/choice/score 判定。内置 64 模型注册表、MCP 四种传输、语音与记忆工具，所有 AI 优化均 fail-open；可通过 CLI 或 SDK 使用。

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

- 三种推理类型：generate/stream 产文本，decide 产出校准的 boolean/choice/score 判定
- 决策提供商按 TypeSafe、Laya、XOR、SubQ、Perplexity、Cloudflare、OpenAI 顺序自动选择
- 支持 Ollama、LM Studio、llama.cpp 三个本地运行时与 MCP 全部 4 种传输
- 模型路由、降级等优化均 fail-open，无密钥时行为与未启用一致

## 适用场景

- 为应用统一接入多家 LLM 提供商并按参数切换
- 工单分诊、内容审核初筛等批量可逆的门控判定
- 用本地运行时（Ollama 等）在自建基础设施上推理
- 通过 MCP 工具服务器扩展内置工具能力

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **The stream runtime for AI applications.**
> L28: **NeuroLink is the stream runtime for AI applications.** Providers — OpenAI, Anthropic, Google, AWS, Azure, Mistral
> L30: Extracted from production systems at Juspay, NeuroLink provides a practical, TypeScript-first way to plug any appli

## 星数曲线

```mermaid
xychart-beta
    title "juspay/neurolink 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 166 --> 186
    line [167, 168, 169, 170, 171, 172, 177, 183, 184, 185, 183, 184, 183]
```

2026-11-29 167 → 2026-12-28 183（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f3c22aa58828` · [字段定义](../../DATASET.md)*
