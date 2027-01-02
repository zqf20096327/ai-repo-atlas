# spunwave/gpuq

⭐ 11 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/spunwave/gpuq) · 个人维护

**Linux 多程序共享 GPU 的调度器：排队、卸载模型、停服务防 OOM**

面向 Linux 单机或多卡环境的 GPU 调度器：按优先级与空闲显存给程序发放租约，放得下的并行运行，放不下的排队等待，或通过卸载 LLM 模型、停止 systemd/Docker/Podman 管理的服务、通知低优先级任务退出等方式腾出空间。对 llama.cpp、Ollama、ComfyUI 等服务器提供 HTTP 请求门控，客户端无需感知。支持 AMD 与 NVIDIA 卡统一调度、KV 缓存驻留重载、必要时停用或迁移图形桌面。脚本安装无需 root，配置格式在 1.0 前可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 租约制调度：按优先级与 VRAM 分配，客户端退出自动释放
- HTTP 门控前置 LLM 服务器与 ComfyUI，请求在 GPU 忙时挂起
- 模型卸载与驻留：卸载后在其他任务结束后带 KV 缓存重载
- 支持 systemd/Docker/Podman 服务控制与桌面停用/迁移策略

## 适用场景

- 家庭服务器上 llama.cpp 与 ComfyUI 共享一张 24GB 显卡
- 游戏 PC 的显卡同时跑本地 AI 任务时避免显存冲突
- 实验室多人在同一台多卡机器上排队跑任务
- 渲染、视频编码等非 AI GPU 任务也纳入同一队列

## 场景标签

 · 领域:系统工具/GPU 资源管理

## 证据(README 行号)

> L28: gpuq is a scheduler for Linux machines with one or more GPUs that hands the cards out in turn,
> L65: gpuq works with any program that uses the GPU, not only AI tools: renders, video encodes,
> L97: - LLM servers, with model unloading: llama.cpp `llama-server`,

## 星数曲线

```mermaid
xychart-beta
    title "spunwave/gpuq 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5d250e4c9ce0` · [字段定义](../../DATASET.md)*
