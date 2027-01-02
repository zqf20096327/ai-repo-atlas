# AEON-7/Qwen3.6-35B-A3B-heretic-NVFP4-DFlash

⭐ 157 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/AEON-7/Qwen3.6-35B-A3B-heretic-NVFP4-DFlash) · [官网](https://huggingface.co/AEON-7/Qwen3.6-35B-A3B-heretic-NVFP4) · 个人维护

**在 DGX Spark 上部署 Qwen3.6-35B NVFP4 模型的 vLLM 镜像与指南**

针对 NVIDIA DGX Spark（GB10/sm_121a）的模型部署工程：提供源码构建的 vLLM 容器镜像（含 7 个补丁）、NVFP4 量化权重与 DFlash 投机解码 drafter 的拉取流程、docker-compose 部署配方与逐参数说明。README 给出各类别单流解码速率、1→64 并发吞吐、16k/32k 长上下文接受率等实测数据，并列明 GB10 专用硬件门槛（其他 GPU 需自行重建镜像）、驱动与 Docker 版本要求。维护者以 Docker 镜像 + HF 权重 + 部署文档形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 源码构建的 vLLM 0.23.0 sm_121a 统一容器镜像，含 7 个补丁
- NVFP4 量化模型权重（~22GB）与 DFlash drafter（~905MB）匿名拉取
- 提供 docker/docker-compose 完整部署配方与逐 flag 说明
- 附单流/并发/长上下文实测数据表与故障排查文档

## 适用场景

- 在 DGX Spark 上以 OpenAI 兼容接口服务该 35B 模型
- 需要 NVFP4 量化加 DFlash 投机解码的本地部署
- 参考其调优 flag 与补丁排查并发崩溃或长上下文问题

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L11: A production-stable deployment of **`AEON-7/Qwen3.6-35B-A3B-heretic-NVFP4`** with **DFlash** speculative decoding o
> L91: ### Hardware (mandatory — image is purpose-built for this only)
> L162: The production container is now the **unified `ghcr.io/aeon-7/aeon-vllm-ultimate:latest`** (= `:2026-06-18-v0.23.0

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/Qwen3.6-35B-A3B-heretic-NVFP4-DFlash 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 151 --> 158
    line [153, 152, 153, 154, 155, 156, 157, 157]
```

2026-12-16 153 → 2027-01-02 157（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `09735c9d7315` · [字段定义](../../DATASET.md)*
