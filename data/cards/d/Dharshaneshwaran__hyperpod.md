# Dharshaneshwaran/hyperpod

⭐ 56 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Dharshaneshwaran/hyperpod) · 个人维护

**把多台消费级笔记本组成 Llama 本地推理池的控制器**

Go 控制平面 + Rust worker + React 面板的本地推理编排原型：在同一可信局域网内通过 UDP 广播发现 worker，采集各机器自由 VRAM 遥测，按测得显存减去每设备 512 MiB 保留量计算确定性张量权重，经 llama.cpp RPC 将 Llama 模型分层分布到 CUDA 与 Metal 设备，并监控 llama-server 进程、在 worker 失联时重建流水线。README 附三机实测数据与失败实验，声明其目标是容量与恢复而非加速；仅限可信局域网、无认证加密。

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

- UDP 发现 + HTTP 心跳注册 worker，按实测自由 VRAM 调度张量分层
- 通过 llama.cpp RPC 跨 CUDA/Metal 设备分布 Llama 3.2 1B/3B 与 3.1 8B
- worker 失联约 3 秒重建流水线并重试同一请求
- React 面板展示拓扑、遥测与每条回答的实际设备归属

## 适用场景

- 用几台已有笔记本聚合显存跑下单卡放不下的 Llama 模型
- 在局域网内演示分布式推理的故障恢复流程
- 观察各节点 GPU/显存/温度等遥测与模型权重实际落点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: HyperPod is a local inference controller that discovers consumer laptops on the
> L151: The controller does not implement transformer kernels. llama.cpp performs the
> L152: actual layer/device offload. HyperPod adds discovery, measured placement,

## 星数曲线

```mermaid
xychart-beta
    title "Dharshaneshwaran/hyperpod 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-25 56 → 2026-12-24 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `73aa6825491e` · [字段定义](../../DATASET.md)*
