# Hal0ai/hal0

⭐ 93 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Hal0ai/hal0) · [官网](https://hal0.dev) · 组织维护

**自托管家庭 AI 推理平台：一台 Linux 主机跑多后端模型槽位**

将一台 Linux 主机（面向 AMD Strix Halo/Ryzen AI Max+ 395 统一内存硬件）转为 OpenAI 兼容的推理设备：聊天、补全、嵌入、重排、转录、语音与图像生成均通过 hal0-api 的 :8080/v1 统一入口提供。每个推理负载以独立 podman 容器槽位运行，由 systemd 管理，带状态机、模型注册表、硬件探测与自动后端选择（ROCm/Vulkan/CUDA/CPU/NPU）、hal0 bench 基准管线、签名更新与回滚。仅支持 Linux + systemd + podman；默认无鉴权（可信局域网定位），无 TLS 终结。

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

- OpenAI 兼容 :8080/v1 单一入口，覆盖聊天/嵌入/重排/转录/TTS/图像生成
- 按能力划分的 podman 容器槽位，systemd 监管与生命周期状态机
- 硬件探测驱动自动后端选择（ROCm/Vulkan/CUDA/CPU/NPU）
- cosign 签名更新带单旗标回滚，Proxmox VE 一行脚本部署

## 适用场景

- 在家里自己的硬件上自托管 OpenAI 兼容推理端点
- 把聊天、嵌入、语音、图像等多个模型能力分槽位统一管理
- 在 Proxmox/LXC 环境部署带 GPU/NPU 直通的家庭推理节点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: hal0 turns a Linux box — ideally a Ryzen AI Max+ 395 with 128 GB of unified
> L69: |**What it is**|One control plane, `hal0-api` on `:8080`, turning a Linux box into an OpenAI-compatible inference a
> L82: |**llama.cpp** / `llama-server` — the inference engine itself.|hal0 runs llama.cpp *inside* systemd-supervised slot

## 星数曲线

```mermaid
xychart-beta
    title "Hal0ai/hal0 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-29", "2026-11-30"]
    y-axis "stars" 83 --> 94
    line [84, 85, 84, 85, 86, 87, 90, 93]
```

2026-10-28 84 → 2026-11-30 93（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `cd160be9fc99` · [字段定义](../../DATASET.md)*
