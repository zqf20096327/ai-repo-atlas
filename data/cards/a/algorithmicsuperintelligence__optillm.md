# algorithmicsuperintelligence/optillm

⭐ 4,379 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/algorithmicsuperintelligence/optillm) · [官网](https://huggingface.co/spaces/algorithmicsuperintelligence/OptiLLM) · 组织维护

**LLM 推理优化代理：免训练提升推理准确率**

OpenAI API 兼容的推理代理服务器，将客户端请求经 20+ 种推理时优化技术（如 MCTS、Best-of-N、CoT Reflection、多智能体等）处理后再发给后端模型，通过增加推理时计算提升数学、代码与逻辑推理任务表现，无需训练或微调。支持任意 OpenAI 兼容端点作为后端，经 LiteLLM 接入 100+ 模型，内置本地推理服务器，可作自托管 LLM 网关使用（负载均衡、故障转移）。提供 pip、Docker 与源码三种运行方式。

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

- OpenAI API 兼容的 drop-in 代理，模型名前缀即可选择优化技术
- 20+ 推理时优化技术，支持 & 流水线与 | 并行组合
- 经 LiteLLM 支持 OpenAI、Cerebras 等 100+ 模型
- proxy 插件可作自托管 LLM 网关，含负载均衡与健康检查

## 适用场景

- 为已有 OpenAI 客户端的应用提升数学/代码推理准确率
- 接入多个模型后端并统一代理管理
- 自托管 LLM 网关实现负载均衡与故障转移
- 本地 HuggingFace 模型上运行 CoT Decoding 等解码技术

## 场景标签

`模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: **OptiLLM** is an OpenAI API-compatible optimizing inference proxy that implements 20+ state-of-the-art techniques 
> L226: ## Use as an LLM gateway
> L228: The `proxy` plugin turns OptiLLM into a self-hosted gateway with load balancing, failover, and health checks acros

## 星数曲线

```mermaid
xychart-beta
    title "algorithmicsuperintelligence/optillm 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4348 --> 4380
    line [4350, 4351, 4352, 4354, 4357, 4361, 4363, 4367, 4368, 4370, 4374, 4376, 4377, 4378, 4378]
```

2026-12-04 4,350 → 2027-01-02 4,378（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b12a1dca6a9f` · [字段定义](../../DATASET.md)*
