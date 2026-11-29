# google-deepmind/cryptids

⭐ 75 · Lean · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/google-deepmind/cryptids) · [官网](https://google-deepmind.github.io/cryptids/) · 组织维护

**给数学研究者的 Lean 4 形式化库：将著名猜想归约到小图灵机停机问题**

包含两个 Lean 4 形式化库：Cryptids 库为 Goldbach、黎曼假设、ZF 一致性、Erdős 三元猜想、Brocard 问题、Tao 弱 Collatz、Legendre、Kurepa、Oppermann 等猜想提供认证的状态归约与端到端停机等价证明；BusyBeaver 库为 BB(6) 与 BB(3,3) holdout 机器提供内核验证的行为证明。所有证明由内核检查且无 sorry，CI 按零公理/构造性/经典三个公理层级审计。通过 lake 构建，配 leanprover/comparator 审计与独立 Python 验证脚本。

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

- 两个 Lean 4 库：猜想检查图灵机（Cryptids/）与 Busy Beaver holdout 证明（BusyBeaver/）
- 全部证明由内核检查、无 sorry，CI 按 0 公理/构造性/经典三级审计
- 包含多个新构造机器（brocard_27、legendre_21、kurepa_19、oppermann_22 等）与状态归约链
- artifacts/ 提供规范转移表与归约文档，verify.py 提供独立验证脚本

## 适用场景

- 在 Lean 4 中检查与复验知名数学猜想的停机归约
- 研究 Busy Beaver holdout 机器的行为证明与 Collatz 类加速
- 为可计算性理论教学或研究获取带出处的机器转移表

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains two Lean 4 (`v4.35.0-rc4`) formalization libraries for small Turing machines whose halting 
> L6: 2. **Busy Beaver Holdouts (`BusyBeaver/`)** — Kernel-verified behavioral proofs (`IsHalt`, `IsNotHalt`, `HasCollatzR

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/cryptids 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 60 --> 77
    line [64, 66, 68, 69, 70, 61, 73, 74, 75, 76, 75, 75]
```

2026-10-27 64 → 2026-11-29 75（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1c99b72f6c76` · [字段定义](../../DATASET.md)*
