# NON-OS/microkernel

⭐ 221 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 个人维护

**面向 AI 的隐私操作系统：Rust 微内核+本地 LLM 推理**

NØNOS 是用 Rust 编写的能力微内核操作系统，定位为在自有硬件上运行 AI 的隐私系统。核心机制包括：能力位系统调用检查（52 个能力位、237 个原生系统调用）、ML-DSA-65+Ed25519 后量子签名、STARK 证明验证内核加载、1,586 个 Lean 4 定理的形式化验证、关机即擦除内存的失忆会话、默认走 Nym/Tor 的隐私网络。内置 Tide 推理引擎在 CPU 上运行本地 LLM（与 llama.cpp 对比的基准），并有 NOX 代币的应用市场 Agora。当前 0.9.4 为未发布的 pre-release，无外部审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 能力微内核：无能力位的调用返回 EPERM，越界 capsule 被 SIGSYS 终止
- Lean 4 形式化验证：1,586 个无 sorry 定理，Kani 有界模型检查
- Tide 本地 CPU 推理引擎，README 给出与 llama.cpp 的解码速度对比基准
- 失忆会话：常规关机擦除缓冲区/内存/密钥库，默认 Nym、可选 Tor

## 适用场景

- 在自有硬件上以本地 LLM 跑 AI 负载而不经外网路由
- 需要后量子签名与形式化验证内核的安全研究环境
- x86_64/aarch64/riscv64 平台的微内核与形式化方法实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **The private operating system for AI.**
> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 
> L76: ## Tide

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 218 --> 222
    line [221, 220, 221, 220, 219, 220, 221, 221]
```

2026-12-16 221 → 2027-01-02 221（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `69d34225f82f` · [字段定义](../../DATASET.md)*
