# NON-OS/microkernel

⭐ 221 · Rust · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 场景的 Rust 能力微内核操作系统**

用 Rust 编写的能力（capability）微内核操作系统，标注支持 x86-64、aarch64（含 Apple silicon 经 QEMU）与 riscv64。核心机制包括：系统调用级 capability 检查、STARK 证明验证的内核加载、ML-DSA-65 与 Ed25519 双签名的发布证书、Lean 4 形式化定理（自称 2,560 条、无 sorry）、关机/panic 时的记忆清除、默认走 Nym/Tor 网络。内置 Tide 在 CPU 上运行本地 LLM（以 llama.cpp 为基准给出解码速度数据），并有以 NOX 代币结算的 Agora 市场。README 明示 0.9.4 未发布、无外部审计。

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

- 系统调用级 capability 隔离与 Lean 4 形式化证明
- STARK 证明验证内核 + 后量子双签名发布证书
- Tide 在 CPU 上运行本地 LLM（Qwen2.5-Coder 实测数据）
- 有序关机清除内存/缓存/密钥库的失忆机制

## 适用场景

- 在自有硬件上运行带本地 LLM 的隐私导向操作系统
- 研究 capability 微内核与形式化验证的实现
- 在隔离环境中运行代理完成带封存测试的开发任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **The private operating system for AI, on hardware the person owns.**
> L5: A capability microkernel in Rust. Post-quantum signatures, Nym and Tor by default, nothing kept
> L87: Qwen2.5-Coder 1.5B Q4_K_M, 4 threads, host runs in one KVM guest, model held in memory (measured.md).


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `978dede2d4b2` · [字段定义](../../DATASET.md)*
