# JuliaAI/MLJModels.jl

⭐ 83 · Julia · MIT · 推送 2026-11-27 · [GitHub](https://github.com/JuliaAI/MLJModels.jl) · 组织维护

**MLJ 的模型注册表及模型查询与代码加载工具库**

MLJModels.jl 是 MLJ 框架的模型注册表所在仓库，同时提供模型搜索与代码加载工具。注册表以 /src/registry 下的 TOML 文件形式存储，收录实现了 MLJ 接口的模型包及其元数据；提供 models() 和 matching() 查询接口与 @load/@iload 加载宏。仓库面向维护注册表与工具的开发者，普通 MLJ 用户无需直接关注该依赖。新模型可通过原生实现或独立接口包两种方式注册。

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

- TOML 文件形式的 MLJ 模型注册表
- models()/matching() 模型搜索接口
- @load/@iload 宏加载模型实现包
- 支持原生实现与独立接口包两种注册方式

## 适用场景

- 查询 MLJ 中已注册的模型接口
- 按条件匹配适合任务的模型
- 将新模型接口注册进 MLJ 生态供用户发现

## 场景标签

 · 领域:机器学习框架/模型注册与检索

## 证据(README 行号)

> L6: Home of the MLJ Model Registry and tools for model search and model code loading.
> L21: - The MLJ Model Registry, a database of packages implementing the MLJ
> L24: - MLJ tools for searching the database (`models(...)` and `matching(...)`) and for loading

## 星数曲线

```mermaid
xychart-beta
    title "JuliaAI/MLJModels.jl 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-05", "2026-12-08"]
    y-axis "stars" 81 --> 84
    line [82, 83, 83]
```

2026-11-08 82 → 2026-12-08 83（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c8b42bd8cd6b` · [字段定义](../../DATASET.md)*
