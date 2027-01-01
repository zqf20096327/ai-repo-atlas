# SliverFold/LLM-Manager

⭐ 21 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/SliverFold/LLM-Manager) · [官网](https://sliverfold.github.io/LLM-Manager/) · 个人维护

**本地 LLM 全栈管理面板：一键安装/启停模型服务、监控 GPU、浏览器聊天**

面向在自己电脑上运行大模型的用户的 Web 管理面板：以卡片形式启动/停止 vLLM、llama.cpp、Ollama、LM Studio 等后端服务，提供实时 GPU/显存/功耗监控、生成吞吐统计与基准测试，内置 LiteLLM 网关对外暴露统一的 OpenAI 兼容 URL，并提供浏览器聊天界面（Hermes）。支持从 UI 一键安装 vLLM、llama.cpp、ComfyUI 等工具，支持 Linux（AppImage）与 Windows（PowerShell 安装脚本），覆盖 AMD ROCm 与 NVIDIA CUDA，可跨多张 AMD GPU 张量并行运行单一模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理 vLLM/llama.cpp/Ollama/LM Studio 等多个本地后端的启停与日志
- 实时 GPU 监控（显存/利用率/温度/功耗）与 token 吞吐、电费成本统计
- LiteLLM 网关提供统一 OpenAI 兼容 URL，支持云 API key 作为后备
- 后端工具的 UI 内一键安装；Radiance 支持多 AMD GPU 张量并行与最长 1M 上下文

## 适用场景

- 在一台机器上集中管理多个本地模型服务而不用敲终端命令
- 监控本地推理的显存占用、吞吐与电费成本
- 给全栈本地模型统一暴露一个 OpenAI 兼容接入点
- 对比基准测试不同后端运行同一模型的表现

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A web dashboard for running AI models on your own computer. Start and stop models
> L11: and puts one OpenAI-compatible URL (via its LiteLLM gateway) in front of the
> L67: Supported backends). Nothing else — vLLM,

## 星数曲线

```mermaid
xychart-beta
    title "SliverFold/LLM-Manager 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 22
    line [3, 5, 8, 11, 12, 14, 19, 20, 21, 21]
```

2026-12-10 3 → 2027-01-01 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `bfa2a54463a3` · [字段定义](../../DATASET.md)*
