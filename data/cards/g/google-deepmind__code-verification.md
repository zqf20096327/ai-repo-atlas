# google-deepmind/code-verification

⭐ 354 · Lean · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/google-deepmind/code-verification) · [官网](https://google-deepmind.github.io/code-verification/) · 组织维护

**libsignal 编译后机器码安全性的 Lean 4 机器检验证明**

包含两套独立的 Lean 4 机器检验安全证明，对象为 libsignal（v0.105.4 + spqr v1.6.0）编译后的 AArch64 机器码及 libsignal-cli 封装：一套基于符号（Dolev–Yao）模型，一套基于计算（博弈）模型，共 23 条核心定理，零 sorry、仅依赖 Lean 三个标准公理。仓库提供 lake 构建验证流程、comparator 内核重放校验脚本，以及可信基与偏差文档。面向需要审计或复现该证明的形式化验证研究者；验证工具需 Linux 加 bubblewrap 沙箱。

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

- 23 条核心定理（9 计算 + 14 符号）零 sorry，仅依赖 Lean 三个标准公理
- 端到端验证链接后的 ELF 二进制，含密码学原语、protobuf 编解码、mallocng 分配与 Rust panic 路径
- comparator 独立内核重放（leanchecker / con-ron）核验定理与可信挑战陈述一致
- BugInjection 目录含 33 条 bug 注入反证

## 适用场景

- 复现或审计 libsignal 机器码级安全证明的可信基与公理依赖
- 在本地用 Lean 4 内核重新核验 23 条核心定理
- 查阅论文到 Lean 声明的逐节映射（PAPER_MAP）

## 场景标签

 · 领域:形式化验证/安全研究

## 证据(README 行号)

> L7: This repository contains two independent, machine-checked Lean 4 security proofs for compiled AArch64 machine code o
> L69: Lean 4.35's `lake comparator` (`comparator/run.sh`) checks that all 23 headline theorems match their trusted challe

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/code-verification 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 253 --> 363
    line [262, 268, 281, 288, 289, 291, 294, 297, 300, 307, 312, 316, 319, 324, 328, 329, 330, 333, 336, 337, 345, 349, 350, 351, 354]
```

2026-11-17 262 → 2026-12-16 354（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `b7f909f6de5e` · [字段定义](../../DATASET.md)*
