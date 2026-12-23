# posit-dev/orbital

⭐ 124 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/posit-dev/orbital) · [官网](https://posit-dev.github.io/orbital/) · 组织维护

**将 sklearn/PyTorch 流水线转成 SQL 在库内执行的转换库**

Python 库，将已训练的 scikit-learn 流水线与 PyTorch 前馈神经网络解析并导出为 SQL 查询，使其可在数据库（示例使用 DuckDB）中直接执行预测，无需目标环境安装 Python。通过 pip extras 按框架安装，支持线性/逻辑回归、树模型、集成模型、MLP 等模型类型；神经网络仅限前馈架构，卷积、循环、注意力与嵌入层不支持。README 标注项目处于开发中，可能存在缺陷或功能缺失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将 sklearn 流水线与 PyTorch 模型导出为可复用的 SQL 查询
- 支持 11 类模型，含随机森林与梯度提升等集成方法
- 按 [sklearn]/[pytorch] extras 分框架安装支持
- 导出的 SQL 可在 DuckDB 等数据库中执行并与原框架预测结果核对

## 适用场景

- 在无法安装 Python 的数据库环境中执行模型预测
- 把训练好的 sklearn/PyTorch 模型部署为 SQL 查询
- 让预测逻辑随 SQL 在其他系统中导出复用

## 场景标签

 · 领域:机器学习/模型部署

## 证据(README 行号)

> L3: Convert SKLearn pipelines and PyTorch neural networks into SQL queries for
> L4: execution in a database without the need for a Python environment.
> L80: Once the SQL is generate, you can use it to run the pipeline on a
> L81: database. From here on the SQL can be exported and reused in other

## 星数曲线

```mermaid
xychart-beta
    title "posit-dev/orbital 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-13", "2026-12-23"]
    y-axis "stars" 121 --> 125
    line [122, 124, 124]
```

2026-11-24 122 → 2026-12-23 124（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6c329ed919e4` · [字段定义](../../DATASET.md)*
