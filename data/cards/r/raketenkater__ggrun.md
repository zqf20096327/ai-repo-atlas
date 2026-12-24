# raketenkater/ggrun

⭐ 288 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/raketenkater/ggrun) · 个人维护

**llama.cpp/ik_llama.cpp 启动器：跨多 GPU 精确分配大 MoE 模型**

为 llama.cpp 与 ik_llama.cpp 提供的启动器：读取 GGUF 与本机硬件（CPU/RAM/GPU/PCIe），推荐适合机器的模型与量化，按带宽权重把层放置到规格不一的 GPU 与内存上，启动前用后端自身的内存测量校验方案。提供模型下载（校验哈希、检查磁盘空间）、终端 UI、OpenAI 兼容 /v1 端点，以及面向 Claude Code 长会话的配置与远程客户端模式。Linux+NVIDIA 为已测试路径；Linux 上从发布标签源码构建（自动获取 Go）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按带宽加权的跨不匹配 GPU 层放置与启动前准入校验
- Linux 上通过 cgroup v2/systemd 做主机内存遏制
- 按模型架构选择已装后端，必要时提供 fork 构建配方
- 模型推荐（按 Artificial Analysis 排名）与带哈希校验的下载

## 适用场景

- 在 VRAM 不一致的多 GPU 机器上运行大 MoE 模型
- 为 Claude Code 等长 agent 会话提供本地模型网关
- 一键推荐并下载适配本机显存/内存的量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A launcher for llama.cpp and ik_llama.cpp. It recommends a model for your machine, places it across mismatched GPUs 
> L5: ggrun is not an inference engine. It reads the GGUF and the hardware: CPU, RAM, GPUs and PCIe links. From those it b
> L64: ## What it adds on top of llama-server

## 星数曲线

```mermaid
xychart-beta
    title "raketenkater/ggrun 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-17", "2026-12-20", "2026-12-24"]
    y-axis "stars" 283 --> 289
    line [284, 285, 286, 287, 288, 288]
```

2026-11-25 284 → 2026-12-24 288（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `996b3e37a394` · [字段定义](../../DATASET.md)*
