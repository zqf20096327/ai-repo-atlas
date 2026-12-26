# bpx03/QEngine

⭐ 311 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**在 RTX 30/40/50 系显卡上本地运行大模型的推理引擎**

QEngine 是一个本地大模型推理服务器，在 Linux 与 Windows 上于 1-3 张 24 GB NVIDIA RTX 3000/4000/5000 显卡运行列出的多个开源模型，按显存规模给出每张卡的模型清单。提供 OpenAI 与 Anthropic 兼容 API（流式、工具调用、结构化输出）、 speculative decoding、最长 1M token 上下文、部分模型的图像/视频输入与 steering vectors，自动按显卡与内存配置上下文与并发。安装方式为 Windows 安装包、Docker 镜像或源码编译；服务端不校验 API key，仅建议在可信网络暴露端口。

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
- 1-3 张 24 GB 显卡运行 9 个模型，附每模型显存/RAM 要求与速度表
- 自动按机器配置拟合上下文、并发数与内存占用
- Windows 安装器带聊天页面与模型下载，Docker 镜像与 Compose 支持

## 适用场景

- 在自己的 RTX 3090/4090 上离线运行大模型推理服务
- 给支持自定义 OpenAI 端点的聊天或编码工具提供本地后端
- 用 Claude Code 通过 Anthropic API 连接本地模型
- 多卡环境下部署长上下文或 MoE 模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: QEngine runs large language models on your own NVIDIA cards (RTX 3000, 4000 and 5000 series), on Linux and Windows.
> L36: - **OpenAI and Anthropic APIs,** with streaming, tool calls and, on most models, structured output

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 65 --> 333
    line [87, 89, 90, 91, 93, 107, 125, 158, 183, 193, 196, 201, 211, 218, 227, 249, 253, 262, 266, 276, 281, 285, 302, 311]
```

2026-11-27 87 → 2026-12-26 311（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3788bfbff712` · [字段定义](../../DATASET.md)*
