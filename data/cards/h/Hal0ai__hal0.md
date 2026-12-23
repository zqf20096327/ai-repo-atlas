# Hal0ai/hal0

⭐ 101 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Hal0ai/hal0) · [官网](https://hal0.dev) · 组织维护

**面向 AMD Strix Halo 的自托管本地 AI 推理平台**

将一台 Linux 机器（推荐 Ryzen AI Max+ 395 与 128 GB 统一内存）转为 OpenAI 兼容的私有推理设备：chat、embeddings、rerank、转录、语音与图像生成统一经 :8080/v1 提供。每个推理负载运行于独立 podman 容器（hal0-slot@ 服务），hal0-api 作为唯一控制面管理 slot 状态机与请求分发。附带 Open WebUI 聊天界面、Hermes agent、Hindsight 记忆服务与硬件探测自动选择后端（ROCm/Vulkan/CUDA/CPU/NPU）。仅支持 Linux + systemd + podman。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容网关 :8080/v1 覆盖 chat/embed/rerank/STT/TTS/图像生成
- 每能力一个 slot，各自独立 podman 容器与硬件后端
- 硬件探测自动选择 ROCm/Vulkan/CUDA/CPU/NPU 后端
- cosign 签名更新的 hal0 update，带单旗标回滚

## 适用场景

- 在家里统一提供 OpenAI 格式的本地推理 API
- 用一台 Strix Halo 机器跑 chat、语音与图像模型
- 需要 slot 级生命周期管理与遥测的 homelab 推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: `hal0-slot@<name>.service` unit. `hal0-api` on `:8080` is the sole control
> L75: |**What it is**|One control plane, `hal0-api` on `:8080`, turning a Linux box into an OpenAI-compatible inference a
> L88: |**llama.cpp** / `llama-server` — the inference engine itself.|hal0 runs llama.cpp *inside* systemd-supervised slot

## 星数曲线

```mermaid
xychart-beta
    title "Hal0ai/hal0 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 86 --> 102
    line [87, 90, 93, 94, 95, 96, 97, 98, 99, 100, 101, 101]
```

2026-11-24 87 → 2026-12-23 101（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7d27e4206696` · [字段定义](../../DATASET.md)*
