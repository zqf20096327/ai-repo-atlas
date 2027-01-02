# bpx03/QEngine

⭐ 538 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**在消费级 NVIDIA RTX 卡上本地运行 LLM 的推理引擎**

从零编写的本地 LLM 推理引擎（MIT 许可），面向在家庭机器上持有 RTX 3000/4000/5000 系列 NVIDIA 显卡的用户，支持 Linux 与 Windows。自有 GPU 实现，支持 1–3 张 24 GB 卡的张量并行、最多 32 路并发会话、长上下文（可达 1M tokens）、RAM/磁盘 KV 缓存、内置 steering vectors 与自适应 draft 解码。通过 OpenAI 或 Anthropic API 对外提供服务；start.sh 交互式引导下载模型并在本机编译构建；Linux 另提供 Docker 镜像，Windows 提供安装包。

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

- 1–3 张 24 GB RTX 卡的张量并行，普通 PCIe 即可，无需 NVLink
- 同时提供 OpenAI 与 Anthropic 两种 API 接口
- 交互式 start.sh 逐项问答配置，在本机编译引擎
- 内置 steering vectors 与自适应 draft 解码加速

## 适用场景

- 在家里 2–3 张 RTX 3090 上搭建本地 LLM 服务
- 给本地的编码 agent 或应用提供 OpenAI/Anthropic 兼容 API
- 在无 NVLink 的普通主板上实现多卡并行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: QEngine runs large language models on your own NVIDIA cards (RTX 3000, 4000 and 5000 series), on Linux and Windows.
> L24: **Not just another inference engine.** QEngine is not a fork, and it is not a shell around somebody else's engine. 
> L66: `start.sh` looks at your computer, asks which model you want, downloads it, builds the engine for your cards and st

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 582
    line [93, 107, 125, 158, 183, 193, 196, 201, 211, 218, 227, 249, 253, 262, 266, 276, 281, 285, 302, 311, 338, 409, 485, 517, 538, 538]
```

2026-12-04 93 → 2027-01-02 538（+445）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `53ffb2e23ebf` · [字段定义](../../DATASET.md)*
