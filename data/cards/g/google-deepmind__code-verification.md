# google-deepmind/code-verification

⭐ 371 · Lean · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/google-deepmind/code-verification) · [官网](https://google-deepmind.github.io/code-verification/) · 组织维护

**为密码学与形式化验证研究者提供 Signal libsignal 机器码级 Lean 4 安全证明**

仓库包含两套独立机器验证的 Lean 4 安全证明：对象是 libsignal v0.105.4 + spqr v1.6.0 编译生成的 AArch64 机器码（封装为 libsignal-cli），分别在符号（Dolev–Yao）模型与计算（博弈）模型下验证，共 23 个头条定理、零 sorry。附 comparator 工具做独立内核重放，BugInjection 目录含 75 个漏洞注入反证。构建需锁定版本的 Lean 4、Rust、LLVM、Zig 及对应 libsignal 源码检出，运行 comparator 需 Linux 的 bwrap 沙箱。面向形式化验证与密码学研究者。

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

- 23 个头条定理（9 计算 + 14 符号），零 sorry，仅依赖 Lean 三个标准公理
- 端到端验证链接后的 AArch64 二进制，覆盖密码原语、protobuf 编解码、mallocng 分配与 Rust panic 路径
- comparator 支持 Lean 4.35 内核重放与可选的 con-ron 快速预筛
- BugInjection 提供 33 符号 + 42 计算共 75 个漏洞注入反证

## 适用场景

- 审查 Signal 协议安全证明的规格与定理陈述
- 复现或审计二进制精化证明的可信基
- 研究符号模型到具体机器码的精化保持方法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: This repository contains two independent, machine-checked Lean 4 security proofs for compiled AArch64 machine code o
> L11: All **23 headline theorems** (9 computational and 14 symbolic) are proved with zero `sorry`s and only Lean's three 

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/code-verification 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 287 --> 378
    line [294, 297, 300, 307, 312, 316, 319, 324, 328, 329, 330, 333, 336, 337, 345, 349, 350, 351, 354, 355, 359, 363, 365, 369, 371, 371]
```

2026-11-24 294 → 2026-12-23 371（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9dc845f60e5d` · [字段定义](../../DATASET.md)*
