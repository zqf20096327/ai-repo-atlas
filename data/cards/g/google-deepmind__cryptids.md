# google-deepmind/cryptids

⭐ 81 · Lean · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/google-deepmind/cryptids) · [官网](https://google-deepmind.github.io/cryptids/) · 组织维护

**图灵机停机问题与数学猜想的 Lean 4 形式化证明库**

Google DeepMind 维护的两个 Lean 4 形式化库：Cryptids/ 为哥德巴赫猜想、黎曼假设、弱 Collatz 猜想等提供小型图灵机的状态归约证明与停机等价语义证明；BusyBeaver/ 提供 BB(6) 与 BB(3,3) holdout 机器的行为证明，部分加速来自自主 agentic 流程的发现。全部证明由 Lean kernel 检查且无 sorry，CI 按三个公理层级（零公理/构造/经典）审计。构建依赖 Lean 4 lake 与预编译 Mathlib 缓存。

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

- 11 个猜想机的认证状态归约与端到端停机等价证明（Halts M ↔ ...）
- BB(6) 与 BB(3,3) holdout 的 kernel 验证行为证明
- CI 按零公理/构造/经典三层公理集审计（comparator JSON）
- verify.py 独立 Python 3 验证脚本

## 适用场景

- 查证特定猜想机（如 goldbach_21、weak_collatz_15）的归约链与证明
- 研究 Busy Beaver holdout 机器的停机/不停机证明
- 在 Lean 4 中复现或扩展图灵机形式化

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains two Lean 4 (`v4.35.0-rc4`) formalization libraries for small Turing machines whose halting 
> L6: 2. **Busy Beaver Holdouts (`BusyBeaver/`)** — Kernel-verified behavioral proofs (`IsHalt`, `IsNotHalt`, `HasCollatzR

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/cryptids 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14"]
    y-axis "stars" 73 --> 82
    line [74, 75, 76, 75, 76, 75, 76, 77, 79, 81, 81]
```

2026-11-15 74 → 2026-12-14 81（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `117eb01ce0bb` · [字段定义](../../DATASET.md)*
