# google-deepmind/code-verification

⭐ 359 · Lean · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/google-deepmind/code-verification) · [官网](https://google-deepmind.github.io/code-verification/) · 组织维护

**用 Lean 4 形式化验证 Signal 机器码安全性的研究证明库**

包含两套针对 libsignal（v0.105.4 + spqr）AArch64 机器码的机器检验安全证明（Dolev–Yao 符号模型与计算博弈模型各一套），共 23 个 headline 定理、零 sorry，覆盖密码学原语、protobuf 编解码、I/O、内存分配与 Rust panic 路径。附带 CLI 验证工具链：通过 lake comparator 校验定理与可信挑战声明一致、从导出声明流在 Lean 内核重放，并提供 trusted-closure 脚本审计公理与可信基础。构建需固定版本的 Lean 4、Rust、protoc、lld 与 Zig，验证工具要求 Linux 与 bubblewrap。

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

- 23 个 headline 定理（9 计算模型 + 14 符号模型）零 sorry，仅依赖 Lean 三条标准公理
- 端到端验证链接后的 AArch64 二进制，无外部 hook 与指令覆盖
- comparator 支持内核级重放与定理声明比对
- 提供可信基础分级文档与公理审计脚本

## 适用场景

- 审计 libsignal 编译产物的机器码级安全证明
- 查看论文各章节与 Lean 声明的对应关系
- 复现或扩展密码协议的形式化验证流程

## 场景标签

 · 领域:形式化验证/安全

## 证据(README 行号)

> L7: This repository contains two independent, machine-checked Lean 4 security proofs for compiled AArch64 machine code o
> L11: All **23 headline theorems** (9 computational and 14 symbolic) are proved with zero `sorry`s and only Lean's three 

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/code-verification 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 274 --> 366
    line [281, 288, 289, 291, 294, 297, 300, 307, 312, 316, 319, 324, 328, 329, 330, 333, 336, 337, 345, 349, 350, 351, 354, 355, 359]
```

2026-11-19 281 → 2026-12-18 359（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `003caa642d58` · [字段定义](../../DATASET.md)*
