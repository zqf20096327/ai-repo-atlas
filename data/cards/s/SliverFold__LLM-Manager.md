# SliverFold/LLM-Manager

⭐ 20 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/SliverFold/LLM-Manager) · [官网](https://sliverfold.github.io/LLM-Manager/) · 个人维护

**本地 LLM 全栈 Web 管理面板：启停模型、监控 GPU、聊天与测速**

以 Flask Web 面板管理本地 LLM 服务栈：以卡片形式启停 vLLM、llama.cpp、Ollama、LM Studio 等后端，提供一键安装器、实时 GPU/显存/功耗监控、经 LiteLLM 网关的 OpenAI 兼容统一 URL 与本地优先→云上回退路由、浏览器内聊天（Hermes UI）及 GuideLLM 负载测试。支持 Linux 与 Windows，支持 AMD ROCm 与 NVIDIA CUDA，含模型与磁盘目录扫描的 Model Map。Windows 分支功能尚在完善中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一键安装器安装 vLLM、llama.cpp、ComfyUI 等组件，无需终端
- 实时监控每 GPU 显存、利用率、温度、功耗与生成吞吐（tokens/sec、TTFT）
- LiteLLM 网关将本地服务与云 API 收敛为一个 OpenAI 兼容 URL，本地优先、云回退
- 支持单模型张量并行跨多块 AMD GPU，上下文长度最高 1M tokens

## 适用场景

- 在浏览器里启停本地模型并查看日志，不想手写命令行
- 统一管理多后端服务并用一个 OpenAI 兼容端点接入其他应用
- 对运行中的模型做基准测试并查看显存/功耗开销
- 在 AMD ROCm 或 NVIDIA CUDA 机器上运行本地 LLM 栈

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A web dashboard for running AI models on your own computer. Start and stop models
> L7: one map, and install the tools you need (vLLM, llama.cpp, Hermes, ComfyUI) from
> L11: and puts one OpenAI-compatible URL (via its LiteLLM gateway) in front of the

## 星数曲线

```mermaid
xychart-beta
    title "SliverFold/LLM-Manager 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 21
    line [3, 5, 8, 11, 12, 14, 19, 20, 20]
```

2026-12-10 3 → 2026-12-26 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `71ffa0dcec95` · [字段定义](../../DATASET.md)*
