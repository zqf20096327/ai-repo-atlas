# google-deepmind/cryptids

⭐ 77 · Lean · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/google-deepmind/cryptids) · [官网](https://google-deepmind.github.io/cryptids/) · 组织维护

**以 Lean 4 形式化小图灵机停机与数学猜想等价的证明库**

包含两个 Lean 4 库：Cryptids 库为哥德巴赫猜想、黎曼假设、ZF 一致性、弱 Collatz 猜想等提供经核验的状态归约与端到端停机等价证明；BusyBeaver 库提供 BB(6) 与 BB(3,3) 待决图灵机的核验证明。所有证明由 Lean 内核检查且无 sorry，CI 按三个公理层级审计。通过 lake 获取 Mathlib 缓存后构建，另附独立 Python 验证脚本；由 Google LLC 版权持有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cryptids 库提供 11 个经核验的状态归约与端到端停机等价证明
- BusyBeaver 库覆盖 BB(6) 与 BB(3,3) 待决机器的行为证明
- 全部证明内核检查无 sorry，CI 按 3 个公理层级审计
- 提供 artifacts/ 转移表与 verify.py 独立 Python 验证脚本

## 适用场景

- 研究猜想与图灵机停机等价的形式化证明
- 查阅 BB(6)/BB(3,3) 待决机器的已核验归约记录
- 复现与审计本仓库的 Lean 4 证明构建

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # Cryptids: Formally Verified Conjecture-Checking & Busy Beaver Turing Machines
> L3: This repository contains two Lean 4 (`v4.35.0-rc4`) formalization libraries for small Turing machines whose halting 
> L5: 1. **Conjecture-Checking Turing Machines (`Cryptids/`)** — Certified state reductions (`goldbach_21`, `goldbach_19`,

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/cryptids 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 60 --> 78
    line [61, 73, 74, 75, 76, 75, 76, 75, 76, 77, 77]
```

2026-11-07 61 → 2026-12-07 77（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5139af84698a` · [字段定义](../../DATASET.md)*
