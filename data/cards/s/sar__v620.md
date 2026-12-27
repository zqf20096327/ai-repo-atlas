# sar/v620

⭐ 10 · Dockerfile · 推送 2026-11-26 · [GitHub](https://github.com/sar/v620) · [官网](https://docs.amd.com/v/u/en-US/rdna2-shader-instruction-set-architecture) · 个人维护

**面向 AMD RDNA2/V620 GPU 的 ROCm 推理与训练镜像构建库**

容器化 CI/CD 构建系统：针对 Radeon PRO V620 与 RDNA2（gfx1030）GPU，基于 ROCm 7.x 从源码编译 vLLM、llama.cpp、HipFire 等推理引擎，并提供 PyTorch/ModelScope 训练镜像（CPT、PEFT、LoRA、QLoRA）。镜像发布到 GitHub Container Registry，运行时以容器方式启动并暴露 OpenAI 兼容 API；README 给出单卡/4 卡张量并行下的模型显存配置表与 SR-IOV 多租户虚拟化方案。使用门槛为需持有目标 AMD GPU 硬件并执行 Docker 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 gfx1030 的 vLLM/llama.cpp/HipFire 源码编译镜像，发布至 GHCR
- 提供推理与训练两类镜像（LoRA/QLoRA via ModelScope Swift、PyTorch+Unsloth）
- 单卡 32GB 与 4 卡 128GB 张量并行的模型/显存配置表
- SR-IOV 将单 GPU 划分为 4 个 vGPU 的多租户推理方案

## 适用场景

- 在 V620/RX 6800/6900 XT 上以容器运行 vLLM 推理服务
- 为 RDNA2 GPU 编译支持 ROCm 的 LLM 推理引擎
- 在 AMD GPU 上做 LoRA/QLoRA 微调训练
- 用 SR-IOV 在单卡上隔离运行多个推理租户

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L7: **v620 Solutions Library** is a containerized CI/CD build system that compiles **vLLM v0.28.x**, **llama.cpp**, and 
> L16: - **`v620/modelscope-gfx1030`** - ModelScope Swift based training image for CPT,PEFT,LoRA,QLoRA workloads
> L200: **vLLM** (Virtual Large Language Model) is a high-throughput LLM serving engine optimized for production deploymen

## 星数曲线

```mermaid
xychart-beta
    title "sar/v620 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-27 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `7a92cc15e213` · [字段定义](../../DATASET.md)*
