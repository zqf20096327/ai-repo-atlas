# bpx03/QEngine

⭐ 276 · Cuda · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向消费级 RTX 显卡的本地 LLM 推理服务器**

C++/CUDA 编写的 LLM 推理服务器，运行于 NVIDIA RTX 3000/4000/5000 系列 GPU，支持 Linux 与 Windows。提供 OpenAI 与 Anthropic 兼容 API（含流式、工具调用、结构化输出），内置七个模型（Qwen、DeepSeek、GLM、gpt-oss 等），支持投机解码、最长 1M token 上下文、图像输入与多卡部署。启动时自动根据显卡与内存配置参数；Windows 提供带本地聊天页面的安装包，Linux 支持 Docker 与源码构建。API key 校验需用户自行通过代理实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容 API，支持流式、工具调用与结构化输出
- 七个内置模型，从单张 8 GB 到三张 24 GB 显卡均有适配配置
- 投机解码、最长约 1M token 上下文、三个模型支持图像输入
- 启动时自动适配显卡数量与可用内存，含 Prometheus 指标面板

## 适用场景

- 在消费级 RTX 显卡上本地部署 LLM 并通过 OpenAI 兼容 API 接入客户端应用
- 为 Claude Code 等编程工具提供本地推理后端
- 多卡环境下运行大参数模型并保持多会话并发
- 处理长文档时启用 1M token 上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: QEngine is an inference server for large language models on consumer NVIDIA GPUs (RTX 3000, 4000 and 5000 series), f
> L13: - **OpenAI and Anthropic APIs,** with streaming, tool calls and, on most models, structured output

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 63 --> 295
    line [82, 85, 87, 89, 90, 91, 93, 107, 125, 158, 183, 193, 196, 201, 211, 218, 227, 249, 253, 262, 266, 276]
```

2026-11-23 82 → 2026-12-22 276（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `29468754f131` · [字段定义](../../DATASET.md)*
