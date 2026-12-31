# gilad-rubin/hypster

⭐ 61 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/gilad-rubin/hypster) · [官网](https://hypster.giladrubin.com) · 个人维护

**Python 配置框架：管理并优化 AI/ML 工作流配置与超参**

以 Python 库形式提供的轻量配置框架，用于声明、嵌套和切换 AI/ML 工作流配置。核心机制包括层级化与条件化配置结构、内置类型注解与校验、原生集成 Optuna 做超参数优化，以及以 WHEN/THEN 规则形式保存可在 notebook 中控制的配置。需 Python 3.10+，通过 uv 或 pip 安装，提供 viz 与 optuna 两个可选扩展。配置函数实例化结果可返回任意对象，并支持输出 JSON schema。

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

- 层级化、可条件切换的嵌套配置，支持类型注解与校验
- 原生集成 Optuna 的超参数优化
- WHEN/THEN 规则作为配置，带 notebook 内置控件
- explore() 可检查条件分支并输出 JSON schema

## 适用场景

- 为 ML/AI 工作流定义可复用的分层配置
- 用 Optuna 对配置参数做超参搜索
- 在 notebook 中交互式探索和切换条件配置分支

## 场景标签

 · 领域:AI/ML 开发工具链

## 证据(README 行号)

> L21:  Hypster is a lightweight configuration framework for managing and optimizing AI & ML workflows
> L28: - 🧪 **Hyperparameter Optimization Built-In**: Native, first-class optuna support

## 星数曲线

```mermaid
xychart-beta
    title "gilad-rubin/hypster 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-12-01 61 → 2026-12-31 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6907f1a6ffd5` · [字段定义](../../DATASET.md)*
