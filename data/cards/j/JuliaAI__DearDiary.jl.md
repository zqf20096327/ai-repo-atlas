# JuliaAI/DearDiary.jl

⭐ 27 · Julia · MIT · 推送 2026-12-25 · [GitHub](https://github.com/JuliaAI/DearDiary.jl) · [官网](https://juliaai.github.io/DearDiary.jl/) · 组织维护

**Julia 的机器学习实验追踪库，记录训练参数、指标与环境**

用 Julia 编写的机器学习实验追踪工具：记录每次训练的参数、指标、保存的文件与完整 Julia 环境（Manifest.toml 快照），默认存于单个 DuckDB 文件，也可通过 HTTP 记录到共享服务器并以内置 web 仪表板浏览。支持迭代管理、指标曲线、环境还原（restore）、模型注册表（staging/production 流转）、项目级权限控制，以及文件系统或 S3 兼容存储的 artifact 后端。面向 Julia 机器学习开发者，需 Julia 1.10 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次运行保存完整 Julia 环境快照，可一键还原依赖树
- 默认单 DuckDB 文件即可运行，无需服务器；多人场景切换 HTTP 共享服务器
- 模型注册表支持版本 staging/production 流转并归档旧版本
- 提供 MCP 服务器接口供 Claude Code 等 AI 助手客户端查询与写入

## 适用场景

- 记录并对比 Julia 机器学习实验的超参数与指标
- 团队共享实验结果并按项目分配读写权限
- 从任意历史迭代还原环境以复现过去的运行
- 管理模型 checkpoint 版本并追踪其来源迭代

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L14: DearDiary records what you train: the parameters you chose, the metrics you got, the files
> L117: result. Established trackers such as MLflow, Weights & Biases, and Aim are Python-first,
> L109: With ModelContextProtocol.jl installed, `DearDiary.run_mcp` serves DearDiary to MCP

## 星数曲线

```mermaid
xychart-beta
    title "JuliaAI/DearDiary.jl 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-04 25 → 2027-01-02 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e51366988621` · [字段定义](../../DATASET.md)*
