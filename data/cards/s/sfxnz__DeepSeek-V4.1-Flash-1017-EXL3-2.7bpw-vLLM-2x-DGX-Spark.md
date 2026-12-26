# sfxnz/DeepSeek-V4.1-Flash-1017-EXL3-2.7bpw-vLLM-2x-DGX-Spark

⭐ 18 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1017-EXL3-2.7bpw-vLLM-2x-DGX-Spark) · 个人维护

**在 2×DGX Spark 上以 vLLM TP=2 部署 DeepSeek 763B 量化模型**

提供在两台 NVIDIA DGX Spark (GB10) 节点上以张量并行 2 运行 DeepSeek-V4.1-Flash-1017 (763B) EXL3 2.7bpw 权重包的部署配方：克隆仓库后 run.sh 自动构建 Docker 镜像、经 hf 下载 405.1 GB 权重、启动 vLLM 与 API 网关（OpenAI Chat Completions / Anthropic Messages / OpenAI Responses 协议），支持视觉输入、1M 上下文、思考模式与推理力度设置。包含性能基准表、KV 缓存内存配置、冒烟测试与质量评估脚本。要求两节点间 ConnectX/RoCE 直连与免密 SSH。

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

- run.sh 一键完成镜像构建、权重下载、vLLM TP=2 与 API 网关启动
- API 网关同时提供 OpenAI Chat Completions / Anthropic Messages / OpenAI Responses 三种协议
- EXL3 2.7bpw mixed-K 量化权重包（405.1 GB），支持 FP8 KV 缓存与 DSpark 投机解码
- 附冒烟测试、基准与质量评估脚本（GSM8K/MMLU/needle）

## 适用场景

- 在两台 DGX Spark 节点上本地部署 763B 量化大模型
- 需要兼容 OpenAI/Anthropic 协议的本地 API 端点
- 对 KV 缓存容量与内存预算做调优实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Serve deepseek-ai/DeepSeek-V4.1-Flash-1017 across two NVIDIA DGX Spark (GB10) nodes at tensor-parallel 2 using vLLM,
> L24: 1. Builds `dsv41-flash-exl3-sm121:e22-perf7` on the head node (or layers `Dockerfile.e22` if `e21-perf6` is already
> L27: 4. Launches TP=2 vLLM (on `127.0.0.1:8001`) + the DeepSeek API gateway (on `0.0.0.0:8000`), audits every patch, and

## 星数曲线

```mermaid
xychart-beta
    title "sfxnz/DeepSeek-V4.1-Flash-1017-EXL3-2.7bpw-vLLM-2x-DGX-Spark 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-25 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `fd1c8b1b13e4` · [字段定义](../../DATASET.md)*
