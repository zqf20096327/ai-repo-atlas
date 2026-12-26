# sfxnz/DeepSeek-V4.1-Flash-EXL3-vLLM-2x-DGX-Spark

⭐ 29 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sfxnz/DeepSeek-V4.1-Flash-EXL3-vLLM-2x-DGX-Spark) · 个人维护

**在 2× DGX Spark 上以 vLLM 服务 DeepSeek-V4.1-Flash EXL3 的部署配方**

一个跨两台 NVIDIA DGX Spark (GB10) 节点以张量并行 2 运行 deepseek-ai/DeepSeek-V4.1-Flash EXL3 量化包的部署配方。包含量化包下载（hf download）、基于 pinned vllm-openai 镜像叠加 Engram-on-disk 与 vllm-exl3 的 Docker 镜像构建、run.sh 启动脚本，以及 smoke_chat/smoke_vision/bench_decode 等验证脚本。记录了多轮解码内核与性能调优campaign的结果。仅面向具备双 Spark 节点、免密 SSH 与约 340 GB/节点磁盘的环境。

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

- 两节点 tensor-parallel 2 服务 EXL3 2.0bpw 量化包
- 基于 pinned vllm-openai 镜像叠加 vllm-exl3 与 Engram-on-disk 层的 Docker 构建
- 提供 run.sh 一键启动与 smoke_chat/smoke_vision/bench_decode 验证脚本
- OpenAI 兼容 API 暴露于 http://127.0.0.1:8000/v1

## 适用场景

- 在双 DGX Spark 集群上本地部署 DeepSeek-V4.1-Flash
- 以量化方式装载超出单节点 UMA 容量的 511 GB 原生权重
- 对本地大模型部署做解码吞吐基准测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: # Serve DeepSeek-V4.1-Flash EXL3 on 2× DGX Spark
> L89: Stock `vllm/vllm-openai` wheels do not load `DeepseekV41ForCausalLM`. The image starts from the pinned `deepseekv41
> L109: The API is `http://127.0.0.1:8000/v1`. The served model is `deepseek-ai/DeepSeek-V4.1-Flash`. Cap is `MAX_NUM_SEQS

## 星数曲线

```mermaid
xychart-beta
    title "sfxnz/DeepSeek-V4.1-Flash-EXL3-vLLM-2x-DGX-Spark 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-25 29 → 2026-12-26 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5cab69cf0393` · [字段定义](../../DATASET.md)*
