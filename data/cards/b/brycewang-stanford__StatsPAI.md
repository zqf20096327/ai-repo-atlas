# brycewang-stanford/StatsPAI

⭐ 397 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护

**为实证研究者提供 Python 原生的 Stata/R 因果推断替代路径**

面向需要在 Stata、R、Python 之间切换的实证研究者，将常见计量与因果推断工作流（OLS、IV、高维固定效应、交错 DiD、断点回归、合成控制、匹配、DML 等）统一到单一 Python API。每个公开函数注册机器可读 schema，并通过内置 statspai-mcp 服务器暴露给 MCP 客户端。覆盖 1,858 个函数、94 个子模块，内置 14 个离线数据集；每个函数带 validation_status 区分数值对齐证据与仅 API 稳定。需 Python 3.10–3.13，部分重型后端为可选 extra。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,858 个注册函数、94 个子模块的统一计量 API
- 每个公开函数带机器可读 schema，内置 statspai-mcp 服务器
- 遵循 Stata vce() 语法与 Stata 18 数值对齐（29 个估计器 1e-6 预算）
- 内置 14 个可离线加载的数据集与验证状态标注

## 适用场景

- 把既有 Stata .do 文件命令直接在 Python 中运行或翻译
- 做 IV、DiD、断点回归等因果推断估计并导出发表级表格
- 让 agent/notebook 通过统一 API 读取结构化估计结果
- 对照 R/Stata 逐数核对教材配套代码结果

## 场景标签

 · 领域:科研/计量经济学与因果推断

## 证据(README 行号)

> L43: - Agent-native access: every public function is registered with a
> L46:  estimators to MCP clients such as Claude Code, Claude Desktop, and Cursor.
> L81: Python 3.10 – 3.13 on Linux and macOS. The core install covers estimation, diagnostics, the bundled

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 373 --> 400
    line [375, 376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397, 398, 396, 396]
```

2026-11-17 375 → 2026-12-16 396（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `21590ecfbfea` · [字段定义](../../DATASET.md)*
