# outerreaches/moonshine

⭐ 10 · Cuda · MIT · 推送 2026-12-21 · [GitHub](https://github.com/outerreaches/moonshine) · 个人维护

**在 128GB AMD Strix Halo 单机上运行 Kimi K3.1 的推理引擎**

面向 AMD ROCm 平台的实验性本地推理引擎，用 C 编写，在单台 128GB 内存、Radeon 8060S (gfx1151) 的 Strix Halo 机器上运行官方 Kimi K3.1 Pro SafeTensors 检查点。机制上把非路由层静态权重常驻 ROCm 显存，仅按需通过 io_uring 从 NVMe 流式读取 MXFP4 路由专家。提供聊天客户端与 OpenAI 兼容的 Chat Completions 服务端，仅文本输入、仅贪心解码，上下文证据止于 64K，同一时刻仅支持单请求。另有独立构建的 MiMo V2.6 Flash 服务通道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 静态权重 ROCm 常驻 + MXFP4 专家经 io_uring 从 NVMe 流式加载
- OpenAI 兼容 Chat Completions 服务端（JSON/SSE）与聊天客户端
- 96 分片检查点离线检查器与多盘 sidecar 放置规划器
- 三条模型通道（K3.1 默认 / MiMo V2.6 Flash / GLM 组件）各自独立入口

## 适用场景

- 在 AMD Strix Halo 设备上本地运行 Kimi K3.1 Pro
- 以 OpenAI 兼容接口为本地模型提供推理服务
- 离线检查与校验官方 SafeTensors 检查点完整性

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L49: Moonshine is a purpose-built inference engine for running large official
> L72: - a one-slot OpenAI-compatible Chat Completions server with JSON and SSE;
> L88: - x86-64 Linux and ROCm only;

## 星数曲线

```mermaid
xychart-beta
    title "outerreaches/moonshine 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `df00b577539b` · [字段定义](../../DATASET.md)*
