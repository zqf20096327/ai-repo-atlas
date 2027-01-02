# robertvoy/ComfyUI-Distributed

⭐ 669 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/robertvoy/ComfyUI-Distributed) · 个人维护

**ComfyUI 扩展：跨多 GPU 与多机分布式并行处理工作流**

ComfyUI 的 custom nodes 扩展，将工作流分发到本地多 GPU、局域网远程机器或云端（如 Runpod）上的 worker 并行执行，结果回收到主节点。支持多 seed 并行出图/出视频、Ultimate SD Upscale 分块分布式放大、图片列表并行处理，并提供 10 个节点、UI 配置面板与编程 API。要求已有 ComfyUI 与 NVIDIA GPU，单图/单视频生成速度不提升，也不合并多卡 VRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地/远程/云/Serverless 四类 worker，本地 GPU 首次启动自动配置
- 两个节点即可把任意工作流转为分布式，支持 load_balance 负载分配
- Ultimate SD Upscale 分块跨 GPU 加速，支持图片与视频
- 提供 POST /distributed/queue 编程接口与 orchestrator-only 模式

## 适用场景

- 用多张 GPU 同时生成更多图片和视频
- 分布式分块加速大图放大工作流
- 把闲置家用机与云 GPU 组成渲染集群
- 主机器只做调度不渲染的无卡编排

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: > **A powerful extension for ComfyUI that enables distributed and parallel processing across multiple GPUs and machi
> L37: ComfyUI Distributed supports four types of workers:
> L48: - ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "robertvoy/ComfyUI-Distributed 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 659 --> 670
    line [660, 661, 662, 663, 664, 665, 667, 669, 669]
```

2026-12-03 660 → 2027-01-02 669（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `357040c3324a` · [字段定义](../../DATASET.md)*
