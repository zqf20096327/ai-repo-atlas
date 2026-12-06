# scitex-ai/scitex-python

⭐ 87 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/scitex-ai/scitex-python) · [官网](https://scitex.ai) · 组织维护

**面向科研工作者的统一 Python 科学工具集，接入 AI agent 接口**

通过共享 Python 命名空间串联各专门科学包（文件 I/O、统计、绘图、文献、论文写作、实验会话），提供五种接口：Python API、CLI、MCP 工具、skills 与 Web API。核心机制是伞形包委托实现给独立叶子包，并通过 scitex-clew 记录数据来源与输入-执行-输出关系以支持结果溯源验证。SciTeX Cloud 处于 alpha 阶段，功能与数据格式可能变动。安装需创建虚拟环境后用 uv pip 安装，可选功能需额外 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五种接口：Python API、CLI、MCP 工具、skills、Web API
- scitex-clew 记录来源数据与依赖关系，支持向后验证
- 伞形命名空间整合 scitex.io/stats/plt/scholar/writer/session 等子包
- FigRecipe 绘图同时保存图形与配方文件

## 适用场景

- 将文献检索、数据分析、绘图到论文写作整合在一个 Python 工作流中
- 让 AI agent 通过 MCP 接口调用统计分析与绘图工具
- 需要追踪结果来源数据的研究可复现场景

## 场景标签

`数据分析` `科研工具` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: SciTeX connects specialized scientific packages through a shared Python namespace, command-line tools, and interface
> L112: |**MCP tools**|`scitex mcp --help`; package tools are discovered from the installed environment|
> L147: scitex-clew records source data and inputs–executable–outputs relationships. Verification follows recorded depende

## 星数曲线

```mermaid
xychart-beta
    title "scitex-ai/scitex-python 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-22", "2026-12-05", "2026-12-06"]
    y-axis "stars" 84 --> 88
    line [86, 85, 86, 87, 87]
```

2026-11-06 86 → 2026-12-06 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c4c8fa17f57b` · [字段定义](../../DATASET.md)*
