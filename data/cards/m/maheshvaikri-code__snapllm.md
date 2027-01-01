# maheshvaikri-code/snapllm

⭐ 44 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/maheshvaikri-code/snapllm) · 个人维护

**本地与云端模型的统一推理网关服务器，带多密钥管理**

一个本地运行的语言模型服务器：用内置 llama.cpp 在本机运行 GGUF 模型，并可连接 vLLM、SGLang、Ollama 和云服务商，通过统一的 OpenAI/Anthropic 兼容 API 对外提供。每个应用或人员分配独立 API key，附角色、限额与用量报表，配置通过 Web UI 完成。提供多模态能力（视觉、Stable Diffusion 图像、语音转写与合成）、MCP 工具接入、路由与负载分发、审计日志与监控集成。不支持将单模型切分到多机，需通过连接 vLLM/SGLang 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型常驻加载，请求按名指定模型，切换不重载
- 兼容 OpenAI 与 Anthropic API 格式，含 /v1/messages、/v1/responses、embeddings、rerank
- API key 分角色与限额，带审计日志、预算告警、Prometheus 指标与 OpenTelemetry 追踪
- 支持 GGUF 文本/视觉模型、Stable Diffusion 图像、语音转写与合成

## 适用场景

- 在本地一台服务器上统一管理团队的语言模型访问与 key 限额
- 给使用 OpenAI/Anthropic SDK 的现有应用切换到本地模型
- 通过路由在多个后端间做故障转移、灰度或按价格选择模型
- 对接 MCP 工具服务器并为每次工具调用留审计记录

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L37: SnapLLM is one server for all your language models. It runs GGUF models on your own
> L38: computer, connects vLLM, SGLang, Ollama and cloud providers, and offers them all through
> L40: with a role, limits and a usage report. Everything can be set up in the web UI.

## 星数曲线

```mermaid
xychart-beta
    title "maheshvaikri-code/snapllm 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-03 44 → 2027-01-01 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `0e143c9a0ec8` · [字段定义](../../DATASET.md)*
