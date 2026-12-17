# SandAI-org/MagiCompiler

⭐ 351 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/SandAI-org/MagiCompiler) · 组织维护

**大模型推理与训练的即插即用编译优化框架**

基于 torch.compile 构建的编译器与运行时增强框架，面向大规模 Transformer 类架构，针对内存墙与算子开销做系统级优化。推理侧跨 Transformer 边界全图捕获，训练侧提供 FSDP 感知的逐层编译；内置选择性异步 offloading 与启发式激活重算，提供 magi_depyf 自省工具包输出编译时间线与子图产物供调试。通过两个装饰器接入，要求 Python ≥3.12、PyTorch 2.9.x/2.12.x 与 CUDA Toolkit，提供预构建 Docker 镜像，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 推理全图捕获与训练 FSDP 感知逐层编译统一覆盖
- 两个装饰器接入，宣称开箱提供 20%+ 额外加速
- 选择性异步 offloading 重叠 H2D 传输与计算
- magi_depyf 工具包自动导出编译时间线与反编译字节流

## 适用场景

- 视频生成等多模态模型推理加速
- 大规模 Transformer 训练降低峰值显存
- 调试 torch.compile 编译产物与子图切分

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L29: MagiCompiler is an advanced compiler and runtime augmentation framework built on top of `torch.compile`. Designed s
> L43: #### 🎯 1. Unified Inference & Training
> L48: #### ⚡️ 2. Easy to Use, Free Gain, Plug and Play

## 星数曲线

```mermaid
xychart-beta
    title "SandAI-org/MagiCompiler 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 336 --> 352
    line [338, 337, 338, 340, 341, 342, 345, 346, 347, 348, 349, 351, 351]
```

2026-11-18 338 → 2026-12-17 351（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `41c46f17f84c` · [字段定义](../../DATASET.md)*
