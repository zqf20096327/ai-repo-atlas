# google-deepmind/code-verification

⭐ 390 · Lean · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/google-deepmind/code-verification) · [官网](https://google-deepmind.github.io/code-verification/) · 组织维护

**对 libsignal 编译机器码的 Lean 4 形式化安全证明库**

包含两套独立机器检查的 Lean 4 安全证明，针对 libsignal v0.105.4（含 spqr v1.6.0）编译出的 AArch64 机器码：分别基于符号（Dolev–Yao）模型与计算（game-based）模型，共 24 个核心定理、零 sorry，并附带 CLI 验证工具（comparator）与可信基审计脚本。证明覆盖密码原语、protobuf 编解码、内存分配与 Rust panic 路径。目标用户为形式化验证与安全研究者，构建需 Lean 4、Rust 等固定版本工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个核心定理（10 计算模型 + 14 符号模型）机器检查通过，零 sorry
- 对链接后的二进制端到端验证，无外部钩子与指令覆盖
- comparator 独立核验定理与可信挑战声明的一致性
- scripts/trusted-closure.sh 计算定理声明闭包并报告公理

## 适用场景

- 审计 libsignal 编译产物的端到端安全证明
- 研究符号模型与计算模型证明在二进制层的衔接
- 复现或核验论文对应的 Lean 形式化声明

## 场景标签

`科研工具` `网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: This repository contains two independent, machine-checked Lean 4 security proofs for compiled AArch64 machine code o
> L11: All **24 headline theorems** (10 computational and 14 symbolic) are proved with zero `sorry`s and only Lean's three
> L49: - **Lean 4** via `elan` (`lean-toolchain` pins `leanprover/lean4:v4.37.0`).

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/code-verification 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 312 --> 397
    line [319, 324, 328, 329, 330, 333, 336, 337, 345, 349, 350, 351, 354, 355, 359, 363, 365, 369, 371, 374, 375, 378, 380, 390]
```

2026-12-01 319 → 2026-12-31 390（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `194117ff6bfa` · [字段定义](../../DATASET.md)*
