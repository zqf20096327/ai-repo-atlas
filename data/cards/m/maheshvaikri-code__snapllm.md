# maheshvaikri-code/snapllm

⭐ 44 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/maheshvaikri-code/snapllm) · 个人维护

**本地与远端多模型统一接入的推理服务器，替代 Ollama 定位**

C++17 实现的本地模型服务器：在本机运行 GGUF 聊天/视觉模型与 Stable Diffusion 图像模型，并可连接 vLLM、SGLang、Ollama 等后端与云服务商，统一暴露兼容 OpenAI 与 Anthropic 的 API。提供 Web UI 管理、按 key 的角色权限与用量报表、路由故障切换、单点登录、审计日志与 Prometheus 监控。面向需要在本地/企业内网部署并集中管理多模型访问的团队；新特性标记 (new)，1.18.1 下载包尚未包含。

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

- 多模型常驻内存，切换已加载模型约 0.3 ms 不需重新加载
- 统一暴露 OpenAI /v1/chat/completions 与 Anthropic /v1/messages API
- 按 API key 的角色/限额/用量报表与审计日志、SSO、Prometheus 指标
- 后端为 llama.cpp 与 stable-diffusion.cpp，支持 CUDA/Metal/CPU

## 适用场景

- 在企业内网用统一 API 网关集中管理多个本地与云端模型
- 为团队每人分发带权限与限额的 API key 并统计用量
- 在无 GPU 的机器上通过 CPU 运行 GGUF 模型
- 为应用配置多模型路由，主模型失败时自动切换

## 场景标签

`推理引擎` `模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L37: SnapLLM is one server for all your language models. It runs GGUF models on your own
> L38: computer, connects vLLM, SGLang, Ollama and cloud providers, and offers them all through
> L73: |**OpenAI API**|`/v1/chat/completions` with streaming. Tool calls, `stop` and `max_completion_tokens` (new)|

## 星数曲线

```mermaid
xychart-beta
    title "maheshvaikri-code/snapllm 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-02 44 → 2026-12-31 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2021ba6f8ab5` · [字段定义](../../DATASET.md)*
