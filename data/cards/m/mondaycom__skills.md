# mondaycom/skills

⭐ 10 · MIT · 推送 2026-11-18 · [GitHub](https://github.com/mondaycom/skills) · [官网](https://developer.monday.com) · 组织维护

**让 AI agent 正确操作 monday.com 的官方技能集**

monday.com 官方发布的 Agent Skills 集合，包含任务管理、项目状态报告、看板搭建、新手引导、文档协作、表单构建 6 个技能，供支持 Agent Skills 标准的 agent（Claude Code、Cursor、OpenAI Codex、OpenCode）调用，通过 monday.com Platform MCP（OAuth 认证）管理看板、条目、文档与表单，并自动处理列格式与平台约定。可通过 npx skills CLI 或克隆仓库复制技能文件夹安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个官方技能覆盖任务管理、报告生成、看板配置、文档与表单
- 经 monday.com Platform MCP 连接，OAuth 认证无需 API token
- 提供 npx skills CLI 与克隆复制两种安装方式
- 兼容任何支持 Agent Skills 标准的 agent

## 适用场景

- 让 Claude Code / Cursor 代理操作 monday.com 看板与条目
- 用 agent 生成项目状态报告、汇总阻塞项与工作量分布
- 为团队工作流自动配置带正确列类型的看板

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Official Agent Skills
> L50: ## Skills
> L52: |Skill|Useful for|

## 星数曲线

```mermaid
xychart-beta
    title "mondaycom/skills 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fb8f9a078c00` · [字段定义](../../DATASET.md)*
