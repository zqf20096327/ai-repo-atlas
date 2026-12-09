# Dosperado74/Ollarc-Intel

⭐ 4 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Dosperado74/Ollarc-Intel) · 个人维护

**在 Intel Arc/Xe iGPU 上经 SYCL 加速运行 Ollama 的 Docker 镜像**

对上游 Ollama 打一组小型补丁，经 llama.cpp 的 SYCL 后端（oneAPI/Level Zero）在 Intel Arc 与 Xe 核显上启用 GPU 推理，并随每个上游版本每日自动重建镜像。提供 JIT 与 AOT（arl-h/dg2/bmg）标签、Open WebUI 搭配的 docker compose 部署、基准测试与 A/B 环境变量脚本。主机需安装 Intel GPU 固件，否则回退 CPU；NPU 有意不使用。MIT 许可，与 Ollama/Intel 无隶属关系。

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

- 跟随上游：每个新 Ollama 版本每日 CI 自动重建
- 支持 Meteor Lake、Arrow Lake、Lunar Lake 核显及 Arc A/B 系独显
- 提供 JIT 与 AOT 预编译内核镜像标签
- 附带 bench.sh 与 ab-env.sh 基准与对比脚本

## 适用场景

- 在 Intel 核显迷你主机上本地运行 Ollama 模型
- 在 Proxmox VE LXC 中部署带 GPU 加速的 Ollama + Open WebUI
- 对比 SYCL 与 Vulkan/OpenVINO 在同一机器上的推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **The current upstream Ollama, accelerated on Intel GPUs through the llama.cpp SYCL backend (oneAPI / Level Zero).**
> L8: Ollama officially supports NVIDIA, AMD and (slower) Vulkan. `ipex-llm` is no longer developed, Vulkan leaves a lot o
> L128: Ollama ≥ 0.40 runs inference through upstream `llama-server` and loads one ggml GPU backend module per GPU family 

## 星数曲线

```mermaid
xychart-beta
    title "Dosperado74/Ollarc-Intel 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-02 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3a4a6a7a676f` · [字段定义](../../DATASET.md)*
