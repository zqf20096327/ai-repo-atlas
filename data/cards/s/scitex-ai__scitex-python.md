# scitex-ai/scitex-python

⭐ 88 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/scitex-ai/scitex-python) · [官网](https://scitex.ai) · 组织维护

**科研工作流的 Python 工具集：文献、统计、绘图、写作统一接口**

通过共享 Python 命名空间串联文献检索（scitex-scholar）、统计（scitex-stats）、图表与 recipe（figrecipe）、LaTeX 写作（scitex-writer）等子包的伞形工具库，提供 Python API、CLI、MCP、skills 与 Web API 五种接口；scitex-clew 记录数据-脚本-输出的溯源链以支持结果核验。面向科研人员及 AI agent，按 extras 选择安装模块。SciTeX Cloud 处于 alpha 阶段，格式可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五种接口：Python API、CLI、MCP 工具、skills、Web API
- scitex-clew 记录 source data 与输入-可执行-输出关系，支持反向溯源核验
- FigRecipe 生成图片同时保存可复现的 recipe 文件
- 按子任务拆分为独立 leaf package，可单独使用

## 适用场景

- 文献综述到论文写作的科研流程管理
- 生成图表时保留可复现的绘图 recipe
- 为 AI agent 提供 MCP 接口操作科研任务
- 记录并核验分析结果的数据溯源

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: SciTeX connects specialized scientific packages through a shared Python namespace, command-line tools, and interface
> L112: |**MCP tools**|`scitex mcp --help`; package tools are discovered from the installed environment|
> L147: scitex-clew records source data and inputs–executable–outputs relationships. Verification follows recorded depende

## 星数曲线

```mermaid
xychart-beta
    title "scitex-ai/scitex-python 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-05", "2026-12-19", "2026-12-20"]
    y-axis "stars" 84 --> 89
    line [85, 86, 87, 88, 88]
```

2026-11-21 85 → 2026-12-20 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6e3c395198d3` · [字段定义](../../DATASET.md)*
