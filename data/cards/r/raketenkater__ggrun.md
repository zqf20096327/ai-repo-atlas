# raketenkater/ggrun

⭐ 286 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/raketenkater/ggrun) · 个人维护

**跨不均质多 GPU 分层加载大 MoE 模型的 llama.cpp 启动器**

为 llama.cpp 和 ik_llama.cpp 提供的启动器：读取 GGUF 模型与硬件信息（CPU、RAM、GPU、PCIe 链路），为不均质的多 GPU+RAM 环境计算显存/内存布局，生成 llama-server 启动命令并在启动前用后端自身的内存测量校验可行性。按带宽加权放置专家层，Linux 下通过 systemd cgroup v2 限制后端内存。支持模型推荐与下载、--dry-run、OpenAI 兼容端点，以及为 Claude Code 长会话预配置参数。测试路径为 Linux+NVIDIA，Go 语言编写，Linux 源码构建、Windows 提供 CUDA 预构建。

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

- 按 GGUF 逐设备核算 KV cache/SWA/compute buffer 的带宽加权分层放置
- 启动前用 llama-fit-params 或 dry-run 做 admission 检查，不合适则重新规划
- Linux 下每个后端运行在独立 cgroup v2 scope 中防止内存击穿整机
- 按模型架构选择已安装后端，无则提供固定 fork 配方或主线 CUDA 构建

## 适用场景

- 用多个不匹配的旧 GPU 跑大 MoE 模型
- 为 Claude Code agent 会话搭建本地长上下文推理后端
- 在一台机器上按当前显存/内存推荐可运行的模型与量化版本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A launcher for llama.cpp and ik_llama.cpp. It recommends a model for your machine, places it across mismatched GPUs 
> L5: ggrun is not an inference engine. It reads the GGUF and the hardware: CPU, RAM, GPUs and PCIe links. From those it b

## 星数曲线

```mermaid
xychart-beta
    title "raketenkater/ggrun 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-04"]
    y-axis "stars" 281 --> 287
    line [282, 283, 284, 285, 284, 285, 286, 286]
```

2026-11-01 282 → 2026-12-04 286（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `dda861339d1a` · [字段定义](../../DATASET.md)*
