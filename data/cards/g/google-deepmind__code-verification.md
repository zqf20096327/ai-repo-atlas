# google-deepmind/code-verification

⭐ 345 · Lean · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/google-deepmind/code-verification) · [官网](https://google-deepmind.github.io/code-verification/) · 组织维护

**Signal 协议编译后机器代码安全性的 Lean 形式化证明集**

为 libsignal（Signal 协议官方 Rust 实现）编译出的 AArch64 机器代码提供两份 AI 生成的安全证明：一份基于符号模型，一份基于计算模型，以 CLI 工具的 ELF 为验证对象，覆盖链接的密码学原语、格式化、I/O 与 panic 路径。仓库组织为 Computational、Symbolic、BugInjection 等目录，提供 lake 构建、comparator 核验、可信闭包审计脚本，并配论文映射文档。面向形式化验证与安全研究者；README 明确列出多处 scope 限制与偏差目录。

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

- 符号模型与计算模型两份独立证明，11 个计算定理全部完成 kernel 检查（0 sorry）
- lake comparator 核验定理与可信挑战声明一致并仅用标准 Lean 公理
- trusted-closure.sh 脚本计算每条定理的传递声明闭包与公理报告
- 31 个已证明 bug 注入反例覆盖历史、合成与自然套件

## 适用场景

- 复现或审计 libsignal CLI 机器代码的安全证明
- 研究 Lean 中计算安全边界的机器代码级细化
- 按 PAPER_MAP.md 从论文章节定位对应 Lean 形式化代码

## 场景标签

`科研工具` `网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: # Formal Verification of Signal's Security in Lean
> L62: ├── Computational/     # Computational (game-based) security specs, proofs, and headline theorems
> L55: For more information, please see the associated paper.

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/code-verification 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 180 --> 360
    line [195, 230, 240, 249, 262, 268, 281, 288, 289, 291, 294, 297, 300, 307, 312, 316, 319, 324, 328, 329, 330, 333, 336, 337, 345, 345]
```

2026-11-12 195 → 2026-12-11 345（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c8e981ce42ff` · [字段定义](../../DATASET.md)*
