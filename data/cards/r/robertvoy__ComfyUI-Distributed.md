# robertvoy/ComfyUI-Distributed

⭐ 669 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/robertvoy/ComfyUI-Distributed) · 个人维护

**ComfyUI 扩展：跨多 GPU 与多机并行分发图像视频生成任务**

以 ComfyUI 自定义节点形式提供分布式并行处理：通过 Distributed Seed/Collector 等节点把工作流拆分到本地、远程、云端与 Serverless 四类 worker 上并行执行，主节点回收结果。支持多 GPU 不同 seed 并行生成、Ultimate SD Upscale 分片加速、图像列表并行处理与负载均衡。不合并多卡显存，也不加速单张图/视频的生成（除 upscale 分片外）。安装需克隆仓库到 custom_nodes 目录并重启 ComfyUI；Docker 环境需自行配置。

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

- 提供约 10 个自定义节点将现有工作流转为分布式执行
- 支持本地、远程、云（Runpod）与 Serverless 四类 worker
- Distributed Collector 带 load_balance，任务自动路由到空闲 GPU
- 提供 Developer API（POST /distributed/queue）以编程方式派发任务

## 适用场景

- 用多张显卡并行批量生成图像或视频
- 把 Ultimate SD Upscale 的分片分发到多台机器加速放大
- 主机器只做协调调度、渲染全部交给远程 worker
- 在 Runpod 云端 GPU 上搭建 worker 扩展本地算力

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: > **A powerful extension for ComfyUI that enables distributed and parallel processing across multiple GPUs and machi
> L54: - ComfyUI
> L55: - Multiple NVIDIA GPUs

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d29d3a362bae` · [字段定义](../../DATASET.md)*
