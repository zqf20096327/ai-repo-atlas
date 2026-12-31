# lm-webui/lm-webui

⭐ 12 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lm-webui/lm-webui) · [官网](https://lmwebui.com) · 组织维护

**本地 AI 统一工作台：一站式运行管理模型、运行时与 Agent**

LM-WebUI 是本地优先的 AI 工作负载控制平面：在单一 React + FastAPI 界面中管理 llama.cpp（GGUF）、MLX、ComfyUI 等推理运行时，配置 Ollama、vLLM、OpenAI、Gemini 等作为 API 提供商，支持多模态聊天、LatentFusion RAG、图像生成、Agent Hub（对接 Claude Code 等 CLI agent）与用量统计。Smart-Modality 路由按请求意图选择执行路径。数据存于本地 ~/.lmwebui/，支持脚本一键安装与 Docker 部署。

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

- Runtime Manager 管理 llama.cpp（GGUF）、MLX、ComfyUI，Ollama/vLLM 配置为 API 提供商
- Smart-Modality 意图路由：自动选择聊天、RAG、网页搜索、视觉或图像生成路径
- LatentFusion RAG 跨文本/图像/音频的共享潜空间检索，RRF 融合
- Agent Hub 多轮续接会话对接 Claude Code、Codex 等 CLI agent

## 适用场景

- 在一处界面运行本地 GGUF/MLX 模型并管理模型下载与服务
- 本地文档、图片、音频统一入检索索引做多模态问答
- 混合使用本地推理与云端 API 并追踪每模型用量

## 场景标签

`模型网关` `AI 助手` `图像生成` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: LM-WebUI is the local-first control plane for AI workloads.
> L76: |**Runtime Manager**|Manages the inference engines and model formats below — llama.cpp (GGUF), MLX, and ComfyUI (im

## 星数曲线

```mermaid
xychart-beta
    title "lm-webui/lm-webui 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-15", "2026-12-28", "2026-12-31"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-31 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `75747065664e` · [字段定义](../../DATASET.md)*
