# sergey-automation/TurboPrefill

⭐ 19 · C++ · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sergey-automation/TurboPrefill) · 个人维护

**为 llama.cpp 多 GPU 层切模式加速长上下文 prefill 的调度优化**

以 llama.cpp 文件覆盖层加辅助脚本的形式提供，通过改执行调度而非模型计算来加速多 GPU 系统上的 prefill，不改变推理结果与数学正确性；仅当内置流水线并行在 prefill 中出现 GPU 闲置（锯齿模式）时由 llama-context.cpp 中的调度器分派启用，其余负载走标准执行路径。公开版基于特定 llama.cpp 提交版本，新版本适配、ROCm 优化与特定模型验证不在 MIT 公开范围内，项目寻求商业化合作伙伴。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 以执行调度（Intra-Prompt Pipeline Scheduling）实现 prefill 加速，不改模型计算
- 基于 split_mode=layer 运行，对 GPU 间通信带宽要求低于 tensor 模式
- 支持多用户负载、VLM 与 MTP 模型，提供多个 llama.cpp 版本的现成 fork
- 带 llama-server 基准测试脚本与多 GPU 配置的基准数据表

## 适用场景

- 在多 GPU（层切模式）上跑本地长上下文推理时降低 prefill 耗时
- GPU 间互连带宽受限（PCIe 等）的多卡推理环境
- 多用户 llama-server 场景下提高整体吞吐

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Multi-GPU prefill acceleration for llama.cpp** (MIT License)
> L20: This repository contains a file overlay for llama.cpp and helper scripts for running `llama-server` benchmarks.

## 星数曲线

```mermaid
xychart-beta
    title "sergey-automation/TurboPrefill 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-04", "2026-12-21"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-22 17 → 2026-12-21 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `68ef6fea149a` · [字段定义](../../DATASET.md)*
