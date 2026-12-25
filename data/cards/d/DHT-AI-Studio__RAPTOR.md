# DHT-AI-Studio/RAPTOR

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/DHT-AI-Studio/RAPTOR) · 组织维护

**面向开发者的多模态 Agent 应用运行时框架**

RAPTOR（代号 Aigle）是由 DHT Solutions 团队开发的开源多模态 AI 框架，面向在视频、音频、图像、文档与组织知识上构建 Agent 应用的企业开发者。提供 MCP 工具、A2A 编排、持久化记忆、混合 BM25/向量 RAG、GraphRAG、评测基准、guardrail 与模型生命周期管理等服务，以 REST、MCP、A2A 接口暴露。0.5 版含 36 个模块（28 个可独立部署），支持 Docker Compose 部署，需外部 Ollama 推理服务器与满足 VRAM 要求的 GPU 主机；guardrail 覆盖尚不完整等限制记录在 CHANGELOG 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 36 个模块 ID，28 个可独立部署，统一 build.py 构建入口
- MCP 工具与 A2A 多 Agent 编排（JSON-RPC、agent cards）
- 混合 BM25+向量 RAG、GraphRAG 与时序知识图谱
- 实时音频聊天（流式 VAD、STT/TTS）与 GDPR/CCPA 合规服务

## 适用场景

- 在企业视频/音频/文档库上构建 Agent 应用与检索服务
- 为 LLM Agent 提供 MCP 工具与跨 Agent 编排能力
- 用评测 API 在自有基础设施部署前验证用例可行性
- 搭建带持久记忆与 guardrail 的企业知识检索管线

## 场景标签

`多智能体` `RAG` `知识图谱` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L31: **RAPTOR** is an enterprise AI runtime for building agentic applications over video, audio, images, documents, and 
> L77: **RAPTOR** is an open-source **multimodal AI framework and agent harness** — an enterprise AI runtime for building 
> L89: 1. **Agent-Native Interfaces**: MCP tools and A2A orchestration (agent cards, JSON-RPC, five spec-compliant sub-age

## 星数曲线

```mermaid
xychart-beta
    title "DHT-AI-Studio/RAPTOR 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-13", "2026-12-25"]
    y-axis "stars" 22 --> 25
    line [23, 24, 23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `36518ed86087` · [字段定义](../../DATASET.md)*
