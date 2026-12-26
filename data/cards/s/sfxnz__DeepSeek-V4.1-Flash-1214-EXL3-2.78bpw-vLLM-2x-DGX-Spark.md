# sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark) · 个人维护

**在 2x DGX Spark 上以 vLLM 服务 DeepSeek-V4.1-Flash 的部署配方**

面向双节点 NVIDIA DGX Spark（GB10, sm_121a）的部署仓库：以 tensor-parallel 2 的 vLLM 运行 DeepSeek-V4.1-Flash-1214 的 2.780 bpw EXL3 混合量化权重包，叠加 DSpark 投机解码与 DeepSeek API 网关（Chat Completions、Anthropic Messages、OpenAI Responses、工具调用、视觉）。./run.sh 自动构建 Docker 镜像、经 hf 下载权重并校验、启动引擎与网关。README 记录 Round 48 解码/预填充/启动基准与 sm_121a 内核优化点。限制：需要两台 DGX Spark 节点、约 450 GB 磁盘与 RoCE 直连。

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

- 双 DGX Spark 节点 TP=2 运行 EXL3 2.780 bpw 量化权重
- API 网关暴露 Chat Completions、Anthropic Messages、OpenAI Responses 路由
- 自动镜像构建、权重下载与 sha256 校验的一键 run.sh
- 内置 stop.sh 排水停止流程与 smoke_chat/smoke_vision 校验脚本

## 适用场景

- 在两台 DGX Spark 上本地部署 DeepSeek-V4.1-Flash 并提供 API 服务
- 复现 Blackwell sm_121a 内核的解码与预填充性能基准
- 需要 OpenAI/Anthropic 兼容路由的本地推理端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Serve deepseek-ai/DeepSeek-V4.1-Flash-1214 across two NVIDIA DGX Spark (GB10) nodes at tensor-parallel 2 using vLLM,
> L30: 1. Builds `dsv41-flash-exl3-sm121:e23-1214` on the head node (`docker/Dockerfile.e23`, layered on `e22-perf7`) and 
> L104: Port `8000` serves the DeepSeek API via `dsv41-api-gateway` (`deepseek-recipe` 0.2.0) in front of vLLM on `127.0.0

## 星数曲线

```mermaid
xychart-beta
    title "sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `3f1071f866b5` · [字段定义](../../DATASET.md)*
