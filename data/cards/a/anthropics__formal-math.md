# anthropics/formal-math

⭐ 1,781 · Lean · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/anthropics/formal-math) · 组织维护

**Anthropic 发布的 Lean 4 机器校验数学形式化项目集**

Anthropic 发布的 Lean 4 形式化仓库：每个子目录是自包含的 Lake 工程，带工具链钉扎与构建说明，按 Palomar 提交模板组织（Challenge.lean / Solution.lean / comparator.json / formalization.yaml）。收录 ζ 函数零点、3SUM/APSP 下界、ETH 反驳、VP≠VNP、格密码等论文级定理的形式化证明，部分项目标注由 Claude 生成。CI 按变更目录选择性验证，通过 lake build 无 sorry 及 Palomar 注册表独立内核（nanoda）与沙箱（landrun）验收。Apache-2.0 许可。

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

- 5 个自包含 Lake 工程，各自钉扎 lean4/Mathlib 工具链版本
- 按 Palomar 提交模板组织并通过注册表独立内核验收
- GitHub Actions 按变更目录选择性验证，支持分拆作业与手动触发
- 部分项目标注由 Claude 生成，论文存于项目文件夹

## 适用场景

- 查阅 Riemann ζ 函数零点等定理的机器校验证明
- 为 Palomar 类形式化挑战准备符合模板的 Lean 工程
- 复用其 CI 工作流验证多个 Lean 项目的正确性

## 场景标签

 · 领域:科研/形式化数学

## 证据(README 行号)

> L3: Machine-checked Lean 4 formalizations published by Anthropic. Each subdirectory is a self-contained Lake project wit
> L7: |`zeta23/`|More than two thirds of the zeros of the Riemann zeta function are simple and on the critical line (Alpög

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/formal-math 星数(近 20 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 161 --> 1928
    line [442, 447, 308, 467, 469, 470, 472, 473, 482, 495, 503, 650, 1022, 1078, 1111, 1132, 1149, 1349, 1617, 1781]
```

2026-11-01 442 → 2026-12-04 1,781（+1,339）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `116faa6fa6c9` · [字段定义](../../DATASET.md)*
