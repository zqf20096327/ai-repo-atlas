# deepnote/vscode-deepnote

⭐ 48 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/deepnote/vscode-deepnote) · [官网](https://marketplace.visualstudio.com/items?itemName=Deepnote.vscode-deepnote) · 组织维护

**把 Deepnote 笔记本功能带进 VS Code/Cursor/Windsurf 的扩展**

面向数据工作者的编辑器扩展：在 IDE 内本地运行 Deepnote 项目笔记本，支持多种块类型、SQL 块、与 Snowflake/BigQuery/Postgres 等 60+ 数据源的原生连接（走 VS Code SecretStorage）、init 笔记本自动执行环境配置、自动生成 requirements.txt，以及与 Deepnote Cloud 双向同步和发布数据应用。要求 VS Code 1.95.0+ 与 Python 3.10+，可连接已有 Jupyter 服务器运行（SQL 等专有块需远端安装 deepnote-toolkit）。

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
- 通过 VS Code 加密 SecretStorage 连接 60+ 数据源
- 与 Deepnote Cloud 双向同步，支持冲突提示与替换
- 支持发布与本地预览 Deepnote 数据应用

## 适用场景

- 在本地 IDE 中编辑和运行 .deepnote 笔记本项目
- 连接 Snowflake/BigQuery/Postgres 等数据源做 SQL 分析
- 团队通过云同步协作同一笔记本文件
- 将笔记本打包发布为数据应用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: # Deepnote in VS Code, Cursor, Windsurf, and Antigravity
> L11: A powerful Visual Studio Code, Cursor, Windsurf, and Antigravity extension that brings Deepnote notebook capabiliti
> L17: - **Rich block types:** Combine Python, Markdown, data visualizations, tables, and more — all in one place

## 星数曲线

```mermaid
xychart-beta
    title "deepnote/vscode-deepnote 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-24"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-11-25 47 → 2026-12-24 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `398100f0f178` · [字段定义](../../DATASET.md)*
