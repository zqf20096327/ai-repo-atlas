# aic0d3r/local-ai-harness

⭐ 50 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**为 GPU 装配本地 LLM 引擎并自动调优编码 agent 的工具**

本地 AI 运行环境管理工具：检测硬件与实测 prefill/decode 速度后，安装并启动选定的本地引擎，切换模型/引擎时自动重调编码 agent 的上下文、输出上限、采样等参数。升级自带自测、失败回滚与降速标记；支持并行 pi 子代理流、token 压缩栈与 taint-gate 安全门。通过桥接服务连接 Claude Code、Codex CLI、OpenCode、Aider 等客户端。Linux 完整支持，Windows 为 beta（仅接线），macOS 为实验性连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令切换引擎与模型，并自动重调 agent 参数
- 升级自测、失败自动回滚、超 5% 降速标记
- 并行 pi 子代理流（实测 8 流总速度提升至 2.69x）
- taint-gate：agent 读取外部内容后对危险命令要求确认

## 适用场景

- 在 Strix Halo / NVIDIA / AMD 本地硬件上跑编码 agent
- 在多个本地引擎间切换而不手工重配 agent
- 用 Claude Code / Codex CLI 等客户端接入本地模型

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L35: solves the engine and agent layers together.
> L76: Maya, gufo, Kyojin, `strix-llama.cpp`, plus your existing Ollama, LM Studio, vLLM, or `llama.cpp` server) and optio

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 37 --> 51
    line [38, 39, 40, 43, 44, 46, 48, 49, 50]
```

2026-11-21 38 → 2026-12-20 50（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a428c8eea5c3` · [字段定义](../../DATASET.md)*
