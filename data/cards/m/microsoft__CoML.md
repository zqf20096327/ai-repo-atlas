# microsoft/CoML

⭐ 100 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/CoML) · 组织维护

**面向数据科学家的 LLM 编程助手，集成 Jupyter 生成代码单元**

CoML（前身为 MLCopilot）是一个面向数据科学家与机器学习开发者的交互式编程助手，基于大语言模型运行。通过 Jupyter Lab/notebook 的魔法命令提供自然语言编程接口：按任务生成代码单元（%coml）、修复上一单元（%comlfix）、建议下一步（%comlinspire）。内置机器学习知识库辅助复杂任务求解；另含独立配置代理组件，可针对任务空间建议 ML 配置。当前固定使用 gpt-3.5-turbo-16k 模型，每次请求约 $0.04，不可更换模型；nbclassic 仅支持 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Jupyter 魔法命令：生成、修复、建议代码单元（%coml/%comlfix/%comlinspire）
- 内置机器学习知识库增强复杂任务求解
- coml.configagent 配置代理可为特定任务建议 ML 配置，提供 CLI 与 Python API
- MIT 许可，pip 包名为 mlcopilot

## 适用场景

- 在 Jupyter Lab 中用自然语言生成数据挖掘/机器学习代码单元
- 快速修复 notebook 中报错的单元格
- 为新的机器学习任务获取超参/配置建议

## 场景标签

`代码生成` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: CoML (formerly MLCopilot) is an interactive coding assistant for data scientists and machine learning developers, em
> L28: 1. `%coml <task>` to prompt CoML to write a cell for your task.
> L36: * Currently, CoML only supports Jupyter Lab and classical Jupyter notebook (nbclassic, and only on Linux platforms)

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/CoML 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-12"]
    y-axis "stars" 99 --> 101
    line [100, 100]
```

2026-12-04 100 → 2026-12-12 100（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8d8d4e0aa4e0` · [字段定义](../../DATASET.md)*
