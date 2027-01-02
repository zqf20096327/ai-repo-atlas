# weblixir/playmaker-ai

⭐ 7 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/weblixir/playmaker-ai) · 组织维护

**本地开源模型的结构化决策服务：给 AI agent 的下一步提供判断**

以服务形式部署的结构化决策引擎，供 AI agent 调用获取下一步决策。单次请求可处理 choice、noul、score 三类问题，可选返回模型判断的 rationale。通过环境变量/.env 配置，接入已有 OpenAI 兼容推理端点（llama.cpp、vLLM、Apple MLX、Ollama 等），无需专用模型或微调。Go 实现，源码构建运行；文档尚未完成，图像/音频不在当前范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单次请求支持 choice、noul、score 三类问题类型
- 可插拔后端：兼容任何 OpenAI 兼容 API（llama.cpp/vLLM/Apple MLX/Ollama）
- 可选 rationale 模式返回模型判断理由
- 环境变量/.env 配置端点、默认模型与系统提示词

## 适用场景

- 为自建 AI agent 提供结构化的决策/评估接口
- 复用现有本地推理服务器而无需更换模型
- 本地部署下对选项进行打分或选择判断

## 场景标签

 · 领域:LLM 基础设施/推理服务

## 证据(README 行号)

> L7: Playmaker AI, similar to Jev and other dedicated AI Decision models, is a structured AI decision service: an _assist
> L18: - **Configurable inference endpoint**: Pluggable backend — works with any OpenAI-compatible API (e.g., llama.cpp, v
> L37: - A running OpenAI-compatible inference server (llama.cpp, vLLM, Apple MLX, Ollama, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "weblixir/playmaker-ai 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-25 6 → 2027-01-02 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0037cc9ada64` · [字段定义](../../DATASET.md)*
