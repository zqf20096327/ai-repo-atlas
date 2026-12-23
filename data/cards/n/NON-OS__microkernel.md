# NON-OS/microkernel

⭐ 221 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 工作负载的隐私微内核操作系统，本地 CPU 运行 LLM**

用 Rust 编写的能力型微内核操作系统，支持 x86-64、aarch64、riscv64。核心机制包括：每次系统调用校验能力位、启动时验证内核的 STARK 证明与 ML-DSA-65 后量子签名、关机时清除内存与缓存的失忆设计、默认经 Nym（备选 Tor）路由网络。通过 Tide 组件在 CPU 上运行本地 LLM（如 Qwen2.5-Coder），并以 llama.cpp 作为测量对照。以 Lean 4 编写 1,586 条定理做形式化验证。当前 0.9.4 未发布，未经过外部审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 能力型微内核：无对应 capability 的调用返回 EPERM，越界 capsule 被 SIGSYS 终止
- 启动时验证内核 STARK 证明与 ML-DSA-65 + Ed25519 双签名
- Tide 在 CPU 上运行本地 LLM，与 llama.cpp 对比的解码测量数据
- 1586 条无 sorry 的 Lean 4 定理覆盖内核模型

## 适用场景

- 在自有硬件上运行注重隐私与内存擦除的操作系统
- 在本机 CPU 上运行小型 LLM 模型
- 研究能力安全与形式化验证的内核设计

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **The private operating system for AI.**
> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 219 --> 222
    line [221, 220, 221, 221]
```

2026-12-16 221 → 2026-12-23 221（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6ec20695b0d7` · [字段定义](../../DATASET.md)*
