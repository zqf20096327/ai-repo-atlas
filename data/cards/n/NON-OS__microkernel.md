# NON-OS/microkernel

⭐ 221 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 的隐私微内核操作系统，本地 CPU 运行 LLM**

用 Rust 编写的能力微内核操作系统，以隐私为默认策略：无持久化存储、默认经 Nym 或 Tor 路由、关机时擦除内存与缓存。安全机制包括能力位系统调用检查、ML-DSA-65 与 Ed25519 双签名、STARK 内核证明与 Lean 4 形式化定理。内置 Tide 组件在 CPU 上运行本地 LLM（以 llama.cpp 为基线给出对比数值），并提供胶囊隔离的 agent 构建环境。支持 x86_64/aarch64/riscv64，用 make 与 Nix 构建，AGPL-3.0 许可。0.9.4 尚未发布，未经过外部审计。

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

- 能力微内核：无能力调用返回 EPERM，越清单调用以 SIGSYS 终止
- Lean 4 定理 1,586 条且无 sorry，含 Kani 有界模型检查
- Tide 在 CPU 上分批流式运行本地 LLM，支持超过内存的模型
- 失忆式会话：关机擦除设备缓冲、进程内存、密钥库与堆

## 适用场景

- 在自有硬件上运行默认走匿名网络的操作系统
- 在本地 CPU 上运行 LLM 且答案可复现
- 以形式化证明为前提的内核安全研究

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 
> L50: |Privacy network|Nym by default, Tor the alternative, Direct on development builds only. No route when the chosen n
> L109: `make` builds the kernel, every capsule and the loader; `make check` runs every proof crate and

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 219 --> 222
    line [221, 220, 221, 221]
```

2026-12-16 221 → 2026-12-22 221（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `30e32dbd0db6` · [字段定义](../../DATASET.md)*
