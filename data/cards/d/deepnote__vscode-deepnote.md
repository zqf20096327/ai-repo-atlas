# deepnote/vscode-deepnote

⭐ 48 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/deepnote/vscode-deepnote) · [官网](https://marketplace.visualstudio.com/items?itemName=Deepnote.vscode-deepnote) · 组织维护

**把 Deepnote 笔记本功能带入 VS Code/Cursor/Windsurf 的扩展**

Deepnote 官方的编辑器扩展，在 VS Code、Cursor、Windsurf、Antigravity 中运行 .deepnote 项目笔记本：支持 Python/Markdown/可视化等多种块类型、开箱即用的 SQL 块、通过 VS Code SecretStorage 加密连接 Snowflake/BigQuery/Postgres 等 60+ 数据源、Init 笔记本自动执行环境配置、自动生成 requirements.txt。可连接已有 Jupyter 服务器（需 deepnote-toolkit 支持特有块），并提供与 Deepnote Cloud 的双向同步、数据应用发布与本地预览。要求 VS Code 1.95.0+ 与 Python 3.10+，仅限桌面端受信任工作区使用同步与发布功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQL 块开箱即用，无需额外扩展
- 通过加密 SecretStorage 连接 Snowflake、BigQuery、Postgres 等 60+ 数据源
- .deepnote 与 .ipynb 兼容的 Deepnote kernel，支持连接已有 Jupyter 服务器
- 与 Deepnote Cloud 双向同步及数据应用发布/预览

## 适用场景

- 在本地 IDE 中编辑和运行 Deepnote 数据科学笔记本
- 直连 Snowflake/BigQuery/Postgres 等数据库跑 SQL 查询
- 团队在本地编辑器与 Deepnote Cloud 之间同步协作同一笔记本
- 把构建产物发布为 Deepnote 数据应用并本地预览

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: A powerful Visual Studio Code, Cursor, Windsurf, and Antigravity extension that brings Deepnote notebook capabiliti
> L18: - **SQL blocks:** Run SQL queries out of the box, no extensions needed
> L127:  - Agent blocks run only when the model provider's API key, such as `OPENAI_API_KEY`, is set in VS Code's own envi

## 星数曲线

```mermaid
xychart-beta
    title "deepnote/vscode-deepnote 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-06", "2026-12-18"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-11-19 47 → 2026-12-18 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a9ce3eca1905` · [字段定义](../../DATASET.md)*
