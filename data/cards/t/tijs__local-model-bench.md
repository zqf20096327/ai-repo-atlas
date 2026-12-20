# tijs/local-model-bench

⭐ 10 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/tijs/local-model-bench) · 个人维护

**在 Apple Silicon Mac 上复现本地 LLM 基准测试的工具**

一套以可复现为目标的本地 LLM 基准测试项目，在 Apple Silicon Mac 上比较模型的 agent 任务质量、完整运行时间、内存与工具调用可靠性，使用 Mei（Swift/MLX）与 llama.cpp（GGUF）两类运行时。测试内容包括合成的家庭工作流、沙箱化的 Python 自动化、缓存行为与解码速度。通过 uv 锁定依赖与配置档案，要求每次重跑使用新的运行时与输出路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基准方法版本冻结（benchmark-v9.x），双种子重复运行并公布逐次审计
- 测试覆盖家庭工作流、含沙箱输入校验的 Python 自动化任务
- 记录峰值有线内存增量、缓存行为与解码/预填充延迟
- GiraffeBench 单次生成 Three.js 页面并在沙箱 Chromium 中校验

## 适用场景

- 在自有 Mac 上复现本地模型基准并对比运行结果
- 评估本地模型在工具调用与 Python 自动化任务上的表现
- 记录本地模型服务在不同 prompt 长度下的内存与延迟数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Reproducible local LLM benchmarks on affordable Apple Silicon Macs. Compare
> L83: - **Serving behavior:** exact runtime/model identity, health, cache behavior,

## 星数曲线

```mermaid
xychart-beta
    title "tijs/local-model-bench 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c35252ce0195` · [字段定义](../../DATASET.md)*
