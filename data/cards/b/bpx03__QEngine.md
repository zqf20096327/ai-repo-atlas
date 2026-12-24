# bpx03/QEngine

⭐ 285 · Cuda · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**消费级 RTX 显卡上的本地 LLM 推理服务器**

面向 NVIDIA RTX 3000/4000/5000 系列消费级显卡的 C++/CUDA 推理服务器，MIT 许可，支持 Linux 与 Windows。提供 OpenAI 与 Anthropic 兼容 API（流式、工具调用、多数模型支持结构化输出），内置 8 个模型，支持投机解码、最长 1M token 上下文、部分模型支持图像输入与 steering vectors，自动按显存配置上下文与并发。Windows 提供带本地聊天页面的安装包，Linux 支持 Docker 与源码构建。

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

- OpenAI 与 Anthropic 兼容 API，支持流式、工具调用与结构化输出
- 单卡最高约 490 tok/s（Qwen4-35B-A3B，RTX 3090）
- 自动按显卡显存与拓扑配置上下文、并发与内存占用
- 多模型并发、prompt cache、空闲会话驻留 RAM

## 适用场景

- 在消费级 RTX 显卡上本地运行大模型推理服务
- 为支持自定义 OpenAI 端点的聊天/编码应用提供本地后端
- 通过 Claude Code 经 Anthropic API 使用本地模型
- 需要 1M token 长上下文的本地推理场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: QEngine is an inference server for large language models on consumer NVIDIA GPUs (RTX 3000, 4000 and 5000 series), 
> L20: - **OpenAI and Anthropic APIs,** with streaming, tool calls and, on most models, structured output

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 65 --> 305
    line [85, 87, 89, 90, 91, 93, 107, 125, 158, 183, 193, 196, 201, 211, 218, 227, 249, 253, 262, 266, 276, 281, 285]
```

2026-11-25 85 → 2026-12-24 285（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d10473f982d6` · [字段定义](../../DATASET.md)*
