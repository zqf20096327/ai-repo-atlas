# bpx03/QEngine

⭐ 285 · Cuda · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向消费级 NVIDIA 显卡的本地 LLM 推理服务器**

用 C++/CUDA 编写的 LLM 推理服务器（MIT 许可），运行于 RTX 3000/4000/5000 系列 Linux/Windows 环境，提供 OpenAI 与 Anthropic 兼容 API（含流式、工具调用、结构化输出）。支持 8 个模型，从单张 8 GB 卡到三张 24 GB 卡；启动时自动按显存/内存适配配置，多会话并发并带提示缓存与 KV 归档，全部模型支持投机解码，多数模型可达 1M token 上下文。Windows 提供带聊天页与模型下载的安装器；Linux 用 Docker 或源码构建。单机开发测试为主，服务器不校验 API key。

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

- OpenAI 与 Anthropic 兼容 API，含流式、工具调用与结构化输出
- 启动时按显卡数量、链路与空闲显存自动适配配置
- 投机解码覆盖所有模型，多数模型支持最长 1M token 上下文
- 四个模型支持图像输入，六个模型支持 steering vectors

## 适用场景

- 在本地 RTX 显卡上通过 OpenAI 兼容端点跑自托管模型
- 给 Claude Code 等客户端提供本地 Anthropic API 后端
- 单机多卡部署长上下文或多会话推理服务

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `84494ebe5884` · [字段定义](../../DATASET.md)*
