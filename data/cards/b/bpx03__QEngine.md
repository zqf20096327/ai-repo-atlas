# bpx03/QEngine

⭐ 281 · Cuda · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向 RTX 3000-5000 消费级显卡的本地 LLM 推理服务器**

用 C++/CUDA 编写的 LLM 推理服务器，在 Linux 和 Windows 上运行 RTX 3000/4000/5000 系列消费级 NVIDIA GPU，提供 OpenAI 与 Anthropic 兼容 API，支持流式输出、工具调用与结构化输出。内置多张卡内存自动适配、prompt cache、投机解码、长上下文（部分模型达 1M tokens）与图像输入；Windows 提供带聊天页面的安装包，Linux 支持 Docker 镜像与源码构建，并暴露 Prometheus 监控指标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI/Anthropic 兼容 API，支持流式、工具调用与结构化输出
- 支持多卡自动适配与投机解码，部分模型上下文达 1M tokens
- Windows 安装包内置聊天页面与模型下载，Linux 提供 Docker 镜像
- 内置仪表盘并暴露 Prometheus 指标

## 适用场景

- 在消费级 RTX 显卡上本地运行 Qwen/DeepSeek 等开源模型
- 为支持自定义 OpenAI 端点的聊天或编码工具提供本地后端
- 通过 Open WebUI 搭建本地浏览器聊天界面
- 在局域网内为多客户端提供并发推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: QEngine is an inference server for large language models on consumer NVIDIA GPUs (RTX 3000, 4000 and 5000 series), 
> L20: - **OpenAI and Anthropic APIs,** with streaming, tool calls and, on most models, structured output
> L27: - **Windows installer** with a chat page and model downloads

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 63 --> 300
    line [82, 85, 87, 89, 90, 91, 93, 107, 125, 158, 183, 193, 196, 201, 211, 218, 227, 249, 253, 262, 266, 276, 281]
```

2026-11-24 82 → 2026-12-23 281（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `86631a1e3331` · [字段定义](../../DATASET.md)*
