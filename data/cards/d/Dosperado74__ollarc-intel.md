# Dosperado74/ollarc-intel

⭐ 5 · Shell · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Dosperado74/ollarc-intel) · 个人维护

**Intel Arc/Xe iGPU 上运行 Ollama 的 SYCL 加速 Docker 镜像**

将上游 Ollama 原版加一组小型补丁，经 llama.cpp SYCL 后端（oneAPI/Level Zero）重新构建，为 Intel Arc 独显与 Meteor/Arrow/Lunar Lake 核显提供 GPU 推理。CI 每 4 小时检查上游新版本并自动重建。模型直接来自 Ollama registry，配合 Open WebUI 使用。要求宿主机安装 Intel GPU 固件；NPU 不使用；AOT 镜像通过补丁修复 >4GB 缓冲问题。提供基准测试与调优文档。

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

- SYCL 后端补丁集随上游 Ollama 新版本自动重建（每 4 小时检查）
- 覆盖 Meteor/Arrow/Lunar Lake iGPU 与 Arc A/B 系列独显，按 GPU 提供 JIT/AOT 镜像标签
- Docker Compose 一键启动 Ollama + Open WebUI，模型直接拉取自 Ollama registry
- 附带 bench.sh 与 ab-env.sh 基准/环境变量 A/B 测试脚本

## 适用场景

- 在 Core Ultra 核显的迷你主机/NAS 上本地跑 LLM
- 用 Arc 独显替代 NVIDIA 做 Ollama 推理
- 对比 SYCL 与 Vulkan/OpenVINO 在同机的推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **The current upstream Ollama, accelerated on Intel GPUs through the llama.cpp SYCL backend (oneAPI / Level Zero).**
> L8: Ollama officially supports NVIDIA, AMD and (slower) Vulkan. `ipex-llm` is no longer developed, Vulkan leaves a lot o
> L54: ## Quick start (Docker + Open WebUI)

## 星数曲线

```mermaid
xychart-beta
    title "Dosperado74/ollarc-intel 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-10 5 → 2026-12-11 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `39060fb76263` · [字段定义](../../DATASET.md)*
