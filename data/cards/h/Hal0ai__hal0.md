# Hal0ai/hal0

⭐ 87 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/Hal0ai/hal0) · [官网](https://hal0.dev) · 组织维护

**AMD Strix Halo 自托管家庭 AI 推理平台：多后端槽位加 OpenAI 兼容网关**

将一台 Linux 主机（目标硬件为带 128GB 统一内存的 Ryzen AI Max+ 395）转为 OpenAI 兼容的私有推理设备：聊天、补全、嵌入、重排、转录、语音与图像生成统一在 :8080/v1 端点。每个推理负载以 podman 容器跑在独立 systemd 槽位中，hal0-api 作为唯一控制面负责槽位状态机、请求分发与仪表盘；提供硬件探测自动选择 ROCm/Vulkan/CUDA/CPU/NPU 后端、模型注册表、基准测试与签名自更新。仅支持 Linux + systemd + podman，不支持 macOS/Windows。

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

- 每能力一个 podman 容器槽位（chat/embed/rerank/STT/TTS/img），各自硬件后端与日志
- OpenAI 兼容 :8080/v1 网关，piped curl 一行安装，组件清单与幂等供应
- 硬件探测自动选择 ROCm/Vulkan/CUDA/CPU/NPU 后端
- cosign 签名发布，hal0 update 支持单旗标回滚

## 适用场景

- 在 Strix Halo 主机上搭建不按 token 计费的私有推理端点
- 把聊天、嵌入、语音、图像生成集中到统一的 OpenAI 兼容 API 后供其他应用调用
- 家庭/实验室环境以 systemd 与容器方式管理多个模型槽位

## 场景标签

`推理引擎` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: `hal0-slot@<name>.service` unit. `hal0-api` on `:8080` is the sole control
> L63: |**What it is**|One control plane, `hal0-api` on `:8080`, turning a Linux box into an OpenAI-compatible inference a
> L76: |**llama.cpp** / `llama-server` — the inference engine itself.|hal0 runs llama.cpp *inside* systemd-supervised slot

## 星数曲线

```mermaid
xychart-beta
    title "Hal0ai/hal0 星数(近 7 点)"
    x-axis ["2026-10-26", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-28"]
    y-axis "stars" 83 --> 88
    line [84, 85, 84, 85, 86, 87, 87]
```

2026-10-26 84 → 2026-11-28 87（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `a027cb937526` · [字段定义](../../DATASET.md)*
