# sfxnz/DeepSeek-V4.1-Flash-EXL3-vLLM-2x-DGX-Spark

⭐ 29 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sfxnz/DeepSeek-V4.1-Flash-EXL3-vLLM-2x-DGX-Spark) · 个人维护

**在 2× DGX Spark 上用 vLLM 部署 DeepSeek-V4.1-Flash 的运行配方**

一套部署配方仓库：在两台 NVIDIA DGX Spark（GB10）节点上以 tensor-parallel 2 运行 DeepSeek-V4.1-Flash 的 EXL3 2.0 bpw 量化权重包，基于定制 vLLM Docker 镜像（含 Engram-on-disk 与 vllm-exl3 叠加层）。提供 git clone、hf download、docker build、./run.sh 的完整流程，内置 smoke/bench 脚本验证可用性，并以多轮 A/B 实验记录各调优开关（spec decode、NCCL、内核 bundle 等）的量化依据。默认部署指向更新的 DeepSeek V4.1 Flash 1214 版本。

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

- 跨 2× DGX Spark（GB10）TP=2 部署 2.0 bpw EXL3 量化权重包
- 定制 Docker 镜像叠加 vllm-exl3 与 Engram-on-disk 支持
- 内置 smoke_chat/smoke_vision/bench_decode 验证与基准脚本
- 多轮 A/B 实验记录调优开关及其量化结果（results/RESULTS.md）

## 适用场景

- 在两台 DGX Spark 节点上本地提供 DeepSeek-V4.1-Flash 的 OpenAI 兼容 API
- 复现带量化依据的 2.0 bpw 极低比特推理配置
- 对解码内核与预取策略做逐开关归因测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L9: Serve an EXL3 pack of deepseek-ai/DeepSeek-V4.1-Flash across two NVIDIA DGX Spark (GB10) nodes at tensor-parallel 2.
> L79: Stock `vllm/vllm-openai` wheels do not load `DeepseekV41ForCausalLM`. The image starts from the pinned `deepseekv41

## 星数曲线

```mermaid
xychart-beta
    title "sfxnz/DeepSeek-V4.1-Flash-EXL3-vLLM-2x-DGX-Spark 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-25 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `805cf8f48713` · [字段定义](../../DATASET.md)*
