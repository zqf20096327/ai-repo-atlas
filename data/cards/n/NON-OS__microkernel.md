# NON-OS/microkernel

⭐ 221 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 工作负载的隐私微内核操作系统，本地 CPU 运行 LLM**

以 Rust 编写的能力微内核操作系统，提供能力位权限检查、STARK 证明验证的内核加载、ML-DSA-65 后量子签名、会话关机擦除（amnesia）、Nym/Tor 默认匿名网络路由。内置 Tide 推理引擎在 CPU 上运行本地 LLM（如 Qwen2.5-Coder），并含 Agora/NOX 应用市场机制。形式化验证用 Lean 4 完成 1,586 条定理。当前 0.9.4 未发布，尚未经外部审计；x86-64 为发布目标，aarch64 可在 QEMU 启动。构建仅需 Nix with flakes。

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

- 能力微内核：无能力位的系统调用返回 EPERM，越清单调用触发 SIGSYS
- Tide 引擎在 CPU 上运行本地 LLM，权重共享读取批量推进会话
- Lean 4 形式化证明 1,586 条定理，无 sorry
- 默认 Nym、备选 Tor，关机擦除设备缓冲与进程内存

## 适用场景

- 在自有硬件上运行不保留状态的本地 LLM 会话
- 研究能力模型微内核与形式化验证的内核设计
- 需要后量子签名与匿名网络的系统实验环境

## 场景标签

`网络安全` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 
> L3: **The private operating system for AI.**

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 220 --> 222
    line [221, 221]
```

2026-12-16 221 → 2026-12-18 221（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6a3fda4b365a` · [字段定义](../../DATASET.md)*
