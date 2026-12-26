# NON-OS/microkernel

⭐ 220 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 场景的隐私操作系统：Rust 能力微内核 + 本地 LLM 运行**

以 Rust 编写的能力型微内核操作系统，定位为'隐私优先、抗量子'：默认经 Nym（Tor 为备选）路由网络，关机时擦除内存与缓存（失忆会话）。关键机制包括：52 个能力位逐系统调用检查、ML-DSA-65+Ed25519 双签名与 STARK 证明的加载器、1,586 条无 sorry 的 Lean 4 定理、191 个胶囊（capsule）隔离单元。内置 Tide 推理引擎在 CPU 上运行本地 LLM（自测为 llama.cpp 的 1.12–1.55 倍解码速度）。支持 x86-64/aarch64/riscv64，构建需 Nix flakes，用 make 从源码编译。0.9.4 尚未发布，无外部审计。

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

- Rust 能力微内核，52 个能力位逐调用检查，无能力调用返回 EPERM
- Lean 4 形式化验证：1,586 条定理、无 sorry，另有 122 个 Kani 有界模型检查
- Tide 引擎在 CPU 上运行本地 LLM（Qwen2.5-Coder 1.5B 实测数据）
- 默认 Nym/Tor 网络路由，关机擦除内存，无持久化除非用户安装

## 适用场景

- 在自有硬件上运行强调隐私与抗量子签名的操作系统
- 在 CPU 上本地运行 LLM 而不经网络外传
- 研究能力型安全与形式化验证微内核的实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **The private operating system for AI.**
> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 
> L109: `make` builds the kernel, every capsule and the loader; `make check` runs every proof crate and
> L110: static check; `make dev-boot` boots a development image under QEMU. Nix with flakes is the only

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 218 --> 222
    line [221, 220, 221, 220, 219, 220]
```

2026-12-16 221 → 2026-12-26 220（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e85225f10a94` · [字段定义](../../DATASET.md)*
