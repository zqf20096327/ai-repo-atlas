# NON-OS/microkernel

⭐ 220 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 个人维护

**面向 AI 隐私场景的 Rust 能力微内核操作系统**

以 Rust 编写的能力微内核操作系统，宣称面向隐私与后量子安全：52 个能力位逐系统调用检查、ML-DSA-65+Ed25519 签名、STARK 证明的加载器、1,586 个 Lean 4 定理、关机即擦除的失忆会话、默认走 Nym/Tor 网络。AI 部分通过 Tide 引擎在 CPU 上本地运行 LLM，并内置 Agora/NOX 交易机制。需 Nix 构建，当前 0.9.4 为未发布的 pre-release，尚未外部审计。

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

- Tide 引擎在 CPU 上运行本地 LLM（Qwen2.5-Coder 1.5B 实测）
- 能力位微内核：无能力的调用返回 EPERM，越清单触发 SIGSYS
- 1,586 个无 sorry 的 Lean 4 定理与 122 个 Kani 有界模型检查
- ML-DSA-65+Ed25519 双签名与 STARK 内核证明，Nym 默认、Tor 备选

## 适用场景

- 在本地 CPU 上以失忆会话方式运行 LLM 推理
- 研究基于能力模型与形式化证明的微内核设计
- 在 QEMU 中启动开发镜像进行系统开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 
> L111: static check; `make dev-boot` boots a development image under QEMU. Nix with flakes is the only

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 218 --> 222
    line [221, 220, 221, 220, 219, 220, 220]
```

2026-12-16 221 → 2026-12-27 220（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `03b6d0912651` · [字段定义](../../DATASET.md)*
