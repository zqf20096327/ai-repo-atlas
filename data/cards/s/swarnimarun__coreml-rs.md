# swarnimarun/coreml-rs

⭐ 16 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/swarnimarun/coreml-rs) · [官网](https://crates.io/crates/coreml-rs) · 个人维护

**为 Rust 开发者提供加载与运行 Apple Core ML 模型的绑定**

基于 objc2 直接绑定 Apple Objective-C 框架的 Rust 库（未构建 Swift bridge），用于在 macOS 上加载 .mlmodel/.mlpackage 文件并执行推理。机制上提供线程安全的 CoreMLModel（Clone + Send + Sync）、ModelPool 并发槽位控制、零拷贝缓冲与批处理、持久化 CompiledCache（flock + LRU 剪枝）、超时与 FallbackPolicy 降级、以及 p50/p95/p99 延迟指标等可观测能力。要求 macOS 12.3+ 与 Rust 1.88+，部分功能需更高 macOS 版本；MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 线程安全模型运行时，支持并发预测与 ModelPool 槽位控制
- 零拷贝缓冲区、动态批处理与批处理错误策略
- 持久化编译缓存（flock、LRU 剪枝）与内存内 idle eviction
- 推理超时、FallbackPolicy 降级与 p50/p95/p99 延迟指标

## 适用场景

- 在 Rust 应用中加载 Core ML 模型做本地推理
- 在 Apple 芯片上通过 CPU/GPU/Neural Engine 运行模型
- 构建并发推理服务并控制缓存与超时行为

## 场景标签

 · 领域:机器学习推理基础设施

## 证据(README 行号)

> L3: Rust-first Core ML bindings for macOS built directly on Apple's Objective-C frameworks via `objc2`. No Swift bridge 
> L14: - **Thread-safe runtime**: `CoreMLModel` is `Clone + Send + Sync` (serving concurrent `&self` predictions); `ModelP

## 星数曲线

```mermaid
xychart-beta
    title "swarnimarun/coreml-rs 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a8d44c3fb2f0` · [字段定义](../../DATASET.md)*
