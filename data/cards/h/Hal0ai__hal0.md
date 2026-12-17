# Hal0ai/hal0

⭐ 100 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Hal0ai/hal0) · [官网](https://hal0.dev) · 组织维护

**自托管家庭 AI 推理平台：一台 Linux 盒子提供 OpenAI 兼容 API**

面向 homelab 运维者的自托管推理平台：把 Linux 主机（推荐 AMD Strix Halo，128GB 统一内存）变成 OpenAI 兼容推理设备，在单一 :8080/v1 端点提供聊天、补全、嵌入、重排、转录、语音与图像生成。每个推理负载以 podman 容器作为独立 systemd slot（agent/brain/coder/embed/img/rerank/tts 等种子槽位）运行，hal0-api 作为唯一控制面管理 slot 状态机、请求分发与仪表盘；安装器探测硬件并自动选择 ROCm/Vulkan/CUDA/CPU/NPU 后端。仅支持 Linux + systemd + podman，不支持 macOS/Windows。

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

- 每能力一个 podman slot：chat/embed/rerank/STT/TTS/image 各自独立容器与硬件后端
- OpenAI 兼容 :8080/v1 单端点，覆盖聊天、嵌入、重排、转录、语音与图像生成
- 硬件探测自动选择 ROCm/Vulkan/CUDA/CPU/NPU 后端，带 hal0 bench 基准管线
- cosign 签名的 tarball 更新路径，hal0 update 支持一键回滚

## 适用场景

- 在家用 Ryzen AI Max+ 395 搭建私有推理设备，不付按 token 计费
- 为局域网内多个应用提供统一的 OpenAI 兼容推理端点
- 在 Strix Halo 上按 slot 分别调度 iGPU 与 NPU 跑不同能力模型

## 场景标签

`推理引擎` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: `hal0-slot@<name>.service` unit. `hal0-api` on `:8080` is the sole control
> L71: |**What it is**|One control plane, `hal0-api` on `:8080`, turning a Linux box into an OpenAI-compatible inference a
> L73: |**Hardware**|First-class on AMD Strix Halo (ROCm iGPU + XDNA NPU); Vulkan and CPU fallbacks everywhere else, plus 

## 星数曲线

```mermaid
xychart-beta
    title "Hal0ai/hal0 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 86 --> 101
    line [87, 90, 93, 94, 95, 96, 97, 98, 99, 100, 100]
```

2026-11-18 87 → 2026-12-17 100（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `3011f66c274b` · [字段定义](../../DATASET.md)*
