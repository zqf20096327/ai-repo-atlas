# Hal0ai/hal0

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Hal0ai/hal0) · [官网](https://hal0.dev) · 组织维护

**面向 AMD Strix Halo 硬件的自托管本地 AI 推理平台**

将一台 Linux 机器（首选配备 128GB 统一内存的 Ryzen AI Max+ 395）转化为私有的 OpenAI 兼容推理设备，在单个 `:8080/v1` 接口上提供聊天、补全、嵌入、重排序、转录、语音和图像生成。每个工作负载作为独立的 podman 容器（`hal0-slot@<name>.service`）运行，由作为唯一控制平面的 `hal0-api` 管理。通过硬件探测实现后端自动选择（ROCm iGPU / XDNA NPU / Vulkan / CUDA / CPU）。安装程序执行预检、种子槽位，并引入一个“大脑管家”模型。仅支持 Linux + systemd + podman。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容网关，覆盖聊天、嵌入、重排序、转录、语音与图像生成
- 每能力独立 podman 容器槽位，systemd 监督与状态机管理
- 硬件探测自动选择 ROCm/Vulkan/CUDA/CPU/NPU 后端
- curl 一行安装，cosign 签名更新与一键回滚

## 适用场景

- 在本地 Strix Halo 机器上自建私有 OpenAI 兼容推理服务
- 按能力隔离管理多个本地模型的运行与硬件后端
- 家庭实验室中统一运行聊天、嵌入、语音与图像模型

## 场景标签

`模型网关` `图像生成` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L16: `hal0-slot@<name>.service` unit. `hal0-api` on `:8080` is the sole control
> L71: |**What it is**|One control plane, `hal0-api` on `:8080`, turning a Linux box into an OpenAI-compatible inference a
> L84: |**llama.cpp** / `llama-server` — the inference engine itself.|hal0 runs llama.cpp *inside* systemd-supervised slot

## 星数曲线

```mermaid
xychart-beta
    title "Hal0ai/hal0 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 83 --> 96
    line [84, 85, 84, 85, 86, 87, 90, 93, 94, 95, 95]
```

2026-11-01 84 → 2026-12-04 95（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d89942b0fea9` · [字段定义](../../DATASET.md)*
