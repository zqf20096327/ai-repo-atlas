# google-deepmind/cryptids

⭐ 77 · Lean · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/google-deepmind/cryptids) · [官网](https://google-deepmind.github.io/cryptids/) · 组织维护

**将数论与可计算性猜想形式化为 Lean 4 图灵机停机等价证明的库**

包含两个 Lean 4 形式化库：Cryptids/ 为 Goldbach、黎曼假设、ZF 一致性、弱 Collatz、Legendre、Kurepa、Oppermann 等猜想提供小图灵机的认证状态归约与端到端停机等价证明（Halts M ↔ 命题）；BusyBeaver/ 提供 BB(6) 与 BB(3,3) holdout 机器的内核验证行为证明，部分加速来自其论文所述自主 agentic 流程。全部证明经 Lean 内核检查且 CI 中按三种公理层级审计，无 sorry；使用 lake 构建，需先拉取 Mathlib 预编译缓存。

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

- 两个 Lean 4 库：猜想归约与 Busy Beaver holdout 行为证明
- 证明无 sorry，CI 按零公理/构造/经典三档公理层级审计
- 附带 verify.py 独立 Python 验证脚本与机器转移表 artifacts

## 适用场景

- 复核各猜想对应图灵机的停机等价形式化证明
- 研究 Busy Beaver holdout 机器的加速与归约
- 基于现有机器表扩展新的状态归约证明

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains two Lean 4 (`v4.35.0-rc4`) formalization libraries for small Turing machines whose halting 
> L6: 2. **Busy Beaver Holdouts (`BusyBeaver/`)** — Kernel-verified behavioral proofs (`IsHalt`, `IsNotHalt`, `HasCollatzR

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `93915b039f7f` · [字段定义](../../DATASET.md)*
