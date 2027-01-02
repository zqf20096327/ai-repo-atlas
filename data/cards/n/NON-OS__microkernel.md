# NON-OS/microkernel

⭐ 221 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 工作负载的隐私操作系统：Rust 能力微内核**

一个用 Rust 编写的能力微内核操作系统，定位为在用户自有硬件上运行的隐私优先 AI 操作系统。核心机制包括：能力位系统调用检查（无能力即 EPERM/SIGSYS）、ML-DSA-65+Ed25519 后量子签名、STARK 证明验证的内核与 capsule 加载、1586 条无 sorry 的 Lean 4 定理、关机即擦除内存的失忆式会话，以及默认走 Nym（备选 Tor）的隐私网络。AI 部分通过 Tide 引擎在 CPU 上本地运行 LLM，Agents 依据预先封存的验收测试构建软件。附带 NOX 代币的 Agora 市场（合同仅部署于主网分叉，未上线）。0.9.4 尚未发布，323 个发布门仅过 3 个，无外部审计。构建仅需 Nix with flakes，通过 make image/run/test 离线构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 能力微内核：52 个能力位逐次系统调用检查，197 个 capsule 各自隔离
- 1586 条 Lean 4 定理（无 sorry）+ STARK 证明的加载链，无可信设置
- Tide 引擎在 CPU 上本地推理 LLM（Qwen2.5-Coder 实测，对比 llama.cpp 1.12x-1.55x）
- 默认 Nym/Tor 路由，无静默直连回退；关机擦除内存/缓存/密钥库

## 适用场景

- 在自有硬件上本地运行 LLM 而不保留状态
- 需要后量子签名与形式化验证内核的场景
- 研究能力安全微内核与 Lean 4 内核证明
- 通过 Agora 市场以 NOX 交易应用/技能包/模型包

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **The private operating system for AI.**
> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 
> L78: Every waiting session advances on one shared read of the weights, a wave; every CPU class gives the same bits, so a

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `27428eddc8c1` · [字段定义](../../DATASET.md)*
