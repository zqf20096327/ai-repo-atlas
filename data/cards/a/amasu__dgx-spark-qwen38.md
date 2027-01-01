# amasu/dgx-spark-qwen38

⭐ 14 · Shell · MIT · 推送 2026-11-09 · [GitHub](https://github.com/amasu/dgx-spark-qwen38) · 个人维护

**在 DGX Spark 上以 docker compose 部署 Qwen3.8-27B 服务的配置集**

提供一组 docker compose 配置，用于在 NVIDIA DGX Spark (GB10) 设备上部署 Qwen3.8-27B 模型服务：当前生产栈为 SGLang + NVFP4 + DFlash2，vLLM+MTP 与 SGLang+DSPARK 作为回滚栈，另有 FP8 legacy 栈。所有栈在 8000 端口暴露 OpenAI 兼容端点；仓库记录引擎×采样器 A/B 基准流程（benchmarking.md 与 bench-matrix.sh），并给出服务镜像的本地构建步骤（需先 git clone 并运行 install.sh 下载约 30 GB 权重）。仅在 DGX Spark 硬件上验证过。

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

- SGLang+NVFP4+DFlash2 生产栈，另保留 vLLM+MTP、SGLang+DSPARK、FP8 legacy 三套 compose 回滚
- 所有栈暴露 OpenAI 兼容端点（端口 8000），上下文 262144 tokens
- bench-matrix.sh 对任意 OpenAI 兼容端点运行固定负载并输出 tok/s 与 JSON 基准记录
- 服务镜像为本地构建标签（不发布到 registry），配置经 env 参数化

## 适用场景

- 在 DGX Spark 设备上部署本地 Qwen3.8-27B 推理服务
- 需要 OpenAI 兼容本地端点供 agent/工具调用场景使用
- 对同一模型不同推理引擎做可复现的吞吐基准对比

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # DGX Spark — Qwen3.8-27B serving (docker compose)
> L3: Compose configs for serving **Qwen3.8-27B** on an NVIDIA DGX Spark (GB10) unit.
> L103: after `docker compose down`. All stacks expose the OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "amasu/dgx-spark-qwen38 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `895c610e2a16` · [字段定义](../../DATASET.md)*
