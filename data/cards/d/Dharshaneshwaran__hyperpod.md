# Dharshaneshwaran/hyperpod

⭐ 56 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Dharshaneshwaran/hyperpod) · 个人维护

**将多台消费级笔记本组成 Llama 本地分布式推理池**

HyperPod 是一个本地推理控制器：在同一可信局域网内通过 UDP 广播发现 worker，采集各机器的实测空闲显存，按确定性权重将 Meta Llama GGUF 模型经 llama.cpp RPC 拆分到 CUDA 与 Metal 设备，并监督 llama-server 进程；worker 掉线时重建推理管线并回传已生成文本。控制器为 Go，worker 为 Rust，前端为 React 仪表盘，展示节点遥测与权重实际分布。局限：仅限可信局域网、无认证加密、跨机分片显著降低吞吐、恢复不保留 KV cache。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于实测空闲 VRAM 的确定性张量权重调度（减 512 MiB 预留/设备）
- worker 掉线后自动重建管线并恢复已生成的部分回答
- 跨 CUDA/Metal 的三机实测部署（Llama 3.2 1B/3B、3.1 8B）
- GPU/显存/温度/电池等遥测采集与 React 仪表盘展示

## 适用场景

- 用多台旧笔记本聚合显存跑单机装不下的 Llama 模型
- 对本地推理进程做掉线检测与自动恢复
- 查看模型权重在各 GPU 上的实际分布与节点遥测

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: HyperPod is a local inference controller that discovers consumer laptops on the
> L154: The controller does not implement transformer kernels. llama.cpp performs the
> L169: controller/   Go control plane, registry, telemetry, scheduler and supervisor

## 星数曲线

```mermaid
xychart-beta
    title "Dharshaneshwaran/hyperpod 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-26 56 → 2026-12-25 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `58c6ab577664` · [字段定义](../../DATASET.md)*
