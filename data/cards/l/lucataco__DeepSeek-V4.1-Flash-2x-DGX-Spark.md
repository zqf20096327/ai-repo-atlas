# lucataco/DeepSeek-V4.1-Flash-2x-DGX-Spark

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/lucataco/DeepSeek-V4.1-Flash-2x-DGX-Spark) · 个人维护

**在两台 DGX Spark 上部署 DeepSeek-V4.1-Flash 的脚本与实测记录**

在两台 NVIDIA DGX Spark（GB10，128GB 统一内存）节点间用 ConnectX-7 线缆做 RoCE 张量并行，以 TensorFold 引擎运行 DeepSeek-V4.1-Flash-1017 的 EXL3 2.9 bpw 权重包。提供部署脚本、官方模板缺失的修复脚本、Dockerfile、预检工具，以及速度与质量实测数据（MMLU/GSM8K 对比官方 API），支持 OpenAI 兼容 API、工具调用、图像输入与推测解码。仓库不含权重，需自备约 540GB 磁盘空间与 Hugging Face CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TensorFold TP2 引擎 + EXL3 2.9 bpw 权重包的双机张量并行部署
- 修复 1017 版本缺失 Jinja chat template 的脚本与校验测试
- 速度与质量实测数据可复现（bench 与 eval 脚本）
- OpenAI 兼容 API，支持 reasoning_effort 分级、工具调用与图像输入

## 适用场景

- 在两台 DGX Spark 上本地运行 DeepSeek 大模型
- 复现作者的双机推理速度与质量基准测试
- 为 Pi coding agent 配置本地 DeepSeek 模型服务

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L6: Serve DeepSeek-V4.1-Flash-1017 on two NVIDIA DGX Spark /
> L12: This repo holds the scripts, the one fix the 1017 release needs, and the speed and quality measurements, so you can
> L94: docker/Dockerfile            TensorFold DeepSeek-V4.1 TP2 engine on nvcr.io/nvidia/pytorch:26.07-py3, pinned commit

## 星数曲线

```mermaid
xychart-beta
    title "lucataco/DeepSeek-V4.1-Flash-2x-DGX-Spark 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `1e79c26a5076` · [字段定义](../../DATASET.md)*
