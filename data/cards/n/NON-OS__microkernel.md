# NON-OS/microkernel

⭐ 220 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 工作负载的隐私后量子能力微内核操作系统**

以 Rust 编写的能力微内核操作系统，定位为在用户自有硬件上运行的隐私系统：默认走 Nym、可选 Tor，关机时擦除设备缓冲、进程内存、密钥库等状态。核心机制包括 52 位能力位的系统调用检查、capsule 隔离与 spawn gate 校验、ML-DSA-65+Ed25519 双签名与 STARK 证明的加载器校验、1,586 条 Lean 4 定理。内置 Tide 推理运行时在 CPU 上运行本地 LLM，并提供 NOX 代币的应用市场 Agora。0.9.4 尚未发布，未通过外部审计。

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

- 能力微内核：无能力的调用返回 EPERM，越清单的 capsule 被 SIGSYS 结束
- Tide 在 CPU 上解码本地 LLM，权重共享读取保证任意 CPU 类别输出一致
- 1,586 条无 sorry 的 Lean 4 定理与 120 个 Kani 有界模型检查
- 默认 Nym、可选 Tor 的隐私路由，关机即擦除状态（amnesia）

## 适用场景

- 在自有硬件上运行带本地 LLM 推理的隔离操作系统
- 需要形式化证明的内核安全研究
- 通过 NOX 市场发布应用、技能包或模型包

## 场景标签

 · 领域:操作系统/系统软件

## 证据(README 行号)

> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 
> L9: The NØNOS desktop, and Files, Editor, Terminal and Processes, from a booted development image

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 220 --> 222
    line [221, 221]
```

2026-12-16 221 → 2026-12-19 221（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8d2f1d60e6f3` · [字段定义](../../DATASET.md)*
