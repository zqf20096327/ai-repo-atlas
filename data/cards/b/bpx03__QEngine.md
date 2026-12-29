# bpx03/QEngine

⭐ 409 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**在 RTX 30/40/50 系显卡上本地运行大模型的推理引擎**

QEngine 是一个 MIT 许可的本地 LLM 推理服务器，面向 NVIDIA RTX 3000/4000/5000 系消费级显卡（1-3 张 24 GB 卡），支持 9 个开源模型，Linux 与 Windows 可用。提供 OpenAI 与 Anthropic 兼容 API，含流式、工具调用与结构化输出；启动时按显卡数量、互联与空闲显存自动配置上下文与并发，支持投机解码、prompt cache、最长 1M token 上下文及部分模型的图像/视频输入。提供 Windows 安装包、Docker 镜像与源码构建三种运行方式，内置监控面板与 Prometheus 指标；服务器不校验 API key，需在可信网络使用。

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

- OpenAI 与 Anthropic 兼容 API，支持流式、工具调用与结构化输出
- 启动时按显卡配置自动适配上下文、并发数与内存占用
- 支持投机解码、prompt cache、最长 1M token 上下文
- 三种运行方式：Windows 安装包、Docker 镜像、CMake 源码构建

## 适用场景

- 在自己的 NVIDIA 显卡上本地运行开源大模型
- 为支持自定义 OpenAI 端点的聊天/编码应用提供本地后端
- 通过 Open WebUI 或 Claude Code 使用本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: QEngine runs large language models on your own NVIDIA cards (RTX 3000, 4000 and 5000 series), on Linux and Windows.
> L36: - **OpenAI and Anthropic APIs,** with streaming, tool calls and, on most models, structured output
> L100: docker run -d --name qengine --restart unless-stopped \

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 59 --> 440
    line [90, 91, 93, 107, 125, 158, 183, 193, 196, 201, 211, 218, 227, 249, 253, 262, 266, 276, 281, 285, 302, 311, 338, 409, 409]
```

2026-11-30 90 → 2026-12-29 409（+319）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7a2919fa4b32` · [字段定义](../../DATASET.md)*
