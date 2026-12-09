# vxxqv/donor-split-audit

⭐ 4 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/vxxqv/donor-split-audit) · [官网](https://vxxqv.github.io/donor-split-audit/) · 个人维护

**检查基准数据划分中供体泄漏的 CLI 审计工具**

针对机器学习基准导出的划分表（TSV）做泄漏审计的命令行工具：比较各 fold 的 train/test 分配表，检出跨划分共享的 donor/section/cell，即使样本与细胞 ID 已改写也能通过 donor 标签发现，并记录支持每条越界的精确源行与输入校验和回执。支持跨研究 donor 对照表（crosswalk）、--counts-only 脱敏输出、locate-unresolved 定位缺失字段行。无运行时依赖，需 Python 3.11+；性能膨胀估计仍需独立评估的基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检出跨 train/test 划分的 donor 重叠并给出精确源行见证
- 回执含输入校验和，可用 verify 命令对原始字节复验
- 支持跨研究 donor crosswalk 与多层级 holdout（donor/cell/section）
- CLI 无运行时依赖，--counts-only 输出可安全共享

## 适用场景

- 发布基准数据集前审计划分是否存在供体泄漏
- 交叉验证中核查 fold 间是否共享同一供体
- 定位导出 TSV 中缺失或未解析的身份字段所在行

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Find a donor shared across train and test even when the exported sample and cell IDs differ. Donor Split Audit compa
> L11: Python 3.11 or newer. The CLI has no runtime dependencies. Install the tagged source in a virtual environment.

## 星数曲线

```mermaid
xychart-beta
    title "vxxqv/donor-split-audit 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-09 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a656ce538315` · [字段定义](../../DATASET.md)*
