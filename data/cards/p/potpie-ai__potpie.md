# potpie-ai/potpie

⭐ 5,822 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/potpie-ai/potpie) · [官网](https://potpie.ai) · 组织维护

**为开发者提供本地代码上下文图的 CLI，供编码 agent 读写**

Potpie 是一个本地运行的 CLI：为每个项目在机器上维护一张上下文图（context graph），将代码与决策、历史修复、负责人、约定等事实关联，每条事实保留来源引用。安装时通过 setup 向导创建 `~/.potpie` 目录、内置图数据库与本地守护进程，并为编码 agent 安装 skills，使 Claude Code、Codex、Cursor、OpenCode 在任务前读取图、任务后记录所学。提供图浏览器 UI、resolve/search/record 等命令，以及 GitHub、Linear、Jira、Confluence 集成；本地使用无需账号，团队共享需配置托管主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为每个项目在本地存储上下文图，事实条目带来源引用
- 为 Claude Code、Codex、Cursor、OpenCode 安装 skills 并自动读写图
- 提供 `potpie ui` 图浏览器与 resolve/search/record 等命令
- 支持 GitHub、Linear、Jira、Confluence 集成，agent 可读取其数据

## 适用场景

- 让编码 agent 在动工前获取仓库决策、修复历史与约定
- 沉淀项目知识供团队与 agent 后续任务复用
- 浏览项目实体之间的关系图
- 通过 agent 记录开发过程中的决策与偏好

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: Potpie is a CLI that stores a context graph for each project on your machine. The graph links code to the decisions
> L31: The wizard creates the Potpie home directory (`~/.potpie`), provisions the local graph database, and starts the dae
> L103: ## Architecture

## 星数曲线

```mermaid
xychart-beta
    title "potpie-ai/potpie 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5803 --> 5823
    line [5804, 5805, 5806, 5809, 5810, 5811, 5812, 5816, 5815, 5814, 5816, 5817, 5818, 5820, 5821, 5822, 5822]
```

2026-11-27 5,804 → 2026-12-26 5,822（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `813595845ecb` · [字段定义](../../DATASET.md)*
