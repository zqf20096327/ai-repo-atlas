# aceintelligence-systems/kultura

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/aceintelligence-systems/kultura) · 组织维护

**自托管本地推理网关：统一 API 管理多个本地引擎的 GPU 占用**

自托管 AI 推理网关，在 Ollama、llama.cpp、KoboldCpp、LM Studio、Jan 五个本地推理引擎前面提供统一 OpenAI 兼容 API、Next.js 聊天界面与 GPU/VRAM 实时遥测，通过 orchestrator 锁序列化模型加载/卸载以协调 GPU 独占。会话、指标与能耗账本持久化到 PostgreSQL（硬依赖，无 SQLite 回退），可选 sidecar 提供语音（Whisper/Kokoro）、RAG 与 MCP 工具访问；含 mock provider 供无 GPU 环境开发调试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容 API（/v1/chat/completions）覆盖五个本地推理引擎
- orchestrator.load_model() 锁序列化模型加载/卸载，避免 VRAM 争用
- 10 Hz GPU 功耗采样与能耗/成本账本写入 PostgreSQL
- 可选 sidecar：语音转写/合成、RAG（bge 嵌入+Docling 解析）、MCP 工具网关
- Zero-GPU mock provider 支持无 GPU/无 Docker 的开发与测试

## 适用场景

- 在一台机器上通过单一 API 接入和切换多个本地推理引擎
- 为 coding agent 等工具提供统一的 OpenAI 兼容本地端点
- 跟踪本地推理的延迟、吞吐、成本与能耗遥测
- 无 GPU 环境下开发调试网关编排与 UI

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Kultura is a self-hosted AI inference gateway that puts a single OpenAI-compatible
> L5: engines (Ollama, llama.cpp, KoboldCpp, LM Studio, Jan), coordinating which one is

## 星数曲线

```mermaid
xychart-beta
    title "aceintelligence-systems/kultura 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-28 7 → 2027-01-01 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5e21d0315405` · [字段定义](../../DATASET.md)*
