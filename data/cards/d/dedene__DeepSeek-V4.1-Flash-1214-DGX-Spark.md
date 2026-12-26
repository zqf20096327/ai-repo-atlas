# dedene/DeepSeek-V4.1-Flash-1214-DGX-Spark

⭐ 3 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dedene/DeepSeek-V4.1-Flash-1214-DGX-Spark) · 个人维护

**在单台 DGX Spark 上部署 DeepSeek V4.1 Flash 量化模型的运行方案**

一套面向 NVIDIA DGX Spark 的本地推理部署仓库：用 Docker Compose 一条命令编译 ds4-dfm-rs 引擎、下载固定版本的 hVQ ~1.6-bit GGUF 权重（基础文件 114 GB 入内存，Engram 查找表 203 GB 留在 SSD 按需读取）并启动 OpenAI 兼容 API，支持文本、图像、推理链与工具调用。附带 .env 配置项、功能自检脚本与 Agent 基准测试结果。限制：实验性质、有损量化、同一时刻只处理一个请求、部分回答可能不终止思考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条 docker compose 命令完成引擎构建、318 GB 权重下载与服务启动
- OpenAI 兼容 API，支持图像输入、thinking 开关与工具调用
- 附 io_uring seccomp 配置避免 7 倍降速，并下载校验 SHA256
- 提供 AgentDojo/BFCL/IFEval 等基准测试数据

## 适用场景

- 在 DGX Spark 上本地运行 DeepSeek V4.1 Flash 量化版
- 为本地 Agent 框架提供 OpenAI 兼容推理端点
- 复现或对比本地 LLM 部署方案的基准表现

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # DeepSeek V4.1 Flash 1214 on a single DGX Spark (ds4-dfm-rs, Docker Compose)
> L3: Serve DeepSeek-V4.1-Flash-1214-VQ-GGUF on one NVIDIA DGX Spark with ds4-dfm-rs, the engine it was built for. One com
> L9: **Hardware:** DGX Spark (GB10, sm_121, aarch64), driver 580, CUDA 13, Docker with the NVIDIA Container Toolkit and C

## 星数曲线

```mermaid
xychart-beta
    title "dedene/DeepSeek-V4.1-Flash-1214-DGX-Spark 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b3946da49ca3` · [字段定义](../../DATASET.md)*
