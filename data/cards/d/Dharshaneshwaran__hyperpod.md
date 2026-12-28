# Dharshaneshwaran/hyperpod

⭐ 57 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Dharshaneshwaran/hyperpod) · 个人维护

**将多台消费级笔记本组成本地运行时以运行 Llama 模型**

HyperPod 是本地推理控制器：在可信局域网内通过 UDP 广播发现装有 worker 的笔记本，测量各机可用 GPU 显存，按确定性权重将 GGUF 模型分层分配到 CUDA/Metal 设备，并经由 llama.cpp RPC 启动和监督 llama-server；worker 掉线时重建流水线并恢复服务。控制器用 Go 编写，worker 用 Rust，前端为 React 仪表盘展示拓扑、遥测与权重落点。README 明确其局限：仅限可信局域网、无加密，且池化聚合的是显存而非算力，拆分后解码吞吐下降。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 测量各机空闲 VRAM 并计算确定性张量权重（预留 512 MiB/设备）
- 通过 llama.cpp RPC 将模型跨 CUDA 与 Metal 设备拆分
- worker 掉线后约 3 秒重建流水线并恢复请求
- React 仪表盘展示拓扑、GPU/显存/温度/电池遥测与真实权重落点

## 适用场景

- 把几台带入门级 GPU 的笔记本拼起来跑单机装不下的 Llama 模型
- 在本地局域网内集中观测各设备的显存与遥测
- 希望推理进程掉线后自动重建服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: HyperPod is a local inference controller that discovers consumer laptops on the
> L163: The controller does not implement transformer kernels. llama.cpp performs the
> L178: controller/   Go control plane, registry, telemetry, scheduler and supervisor

## 星数曲线

```mermaid
xychart-beta
    title "Dharshaneshwaran/hyperpod 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-27", "2026-12-28"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-11-29 56 → 2026-12-28 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a0654606426a` · [字段定义](../../DATASET.md)*
