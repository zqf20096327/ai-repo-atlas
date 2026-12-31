# bpx03/QEngine

⭐ 517 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向 RTX 30/40/50 系显卡的本地 LLM 推理引擎**

QEngine 是在自有 NVIDIA RTX 3000/4000/5000 系显卡（1–3 张 24 GB）上运行大语言模型的本地推理引擎，支持 Linux 与 Windows。提供 OpenAI 与 Anthropic 兼容 API（含流式、工具调用、结构化输出），按显卡数量组织可用模型，启动时自动适配上下文长度、并发数与内存占用；支持投机解码、prompt 缓存、最长 1M 上下文、部分模型的图像/视频输入与 steering vectors。Windows 提供安装器，Linux 支持 Docker 与源码构建。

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

- OpenAI 与 Anthropic 兼容 API，含流式、工具调用与结构化输出
- 启动时自动按显卡数量、互联与空闲内存适配上下文与并发
- 所有模型支持投机解码，多数模型最长 1M token 上下文
- Windows 安装器带聊天页面与模型下载

## 适用场景

- 在自己的 RTX 显卡上本地运行 Qwen、DeepSeek、GLM 等模型
- 为本地应用提供 OpenAI/Anthropic 兼容的推理 API
- 在多张消费级显卡间分配运行大参数模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: QEngine runs large language models on your own NVIDIA cards (RTX 3000, 4000 and 5000 series), on Linux and Windows.
> L37: - **OpenAI and Anthropic APIs,** with streaming, tool calls and, on most models, structured output
> L101: docker run -d --name qengine --restart unless-stopped \

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 49 --> 559
    line [91, 93, 107, 125, 158, 183, 193, 196, 201, 211, 218, 227, 249, 253, 262, 266, 276, 281, 285, 302, 311, 338, 409, 485, 517]
```

2026-12-02 91 → 2026-12-31 517（+426）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `54b9b6fb87fd` · [字段定义](../../DATASET.md)*
