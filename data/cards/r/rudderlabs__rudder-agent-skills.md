# rudderlabs/rudder-agent-skills

⭐ 20 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rudderlabs/rudder-agent-skills) · [官网](https://www.rudderstack.com/) · 组织维护

**教 AI 编码代理操作 RudderStack 全套工具的技能集与插件市场**

面向 Claude Code、Cursor 及 40+ AI 代理的 RudderStack Agent Skills 集合，打包为一个插件市场与七个插件加一个伞形安装器。技能覆盖事件埋点、跟踪计划、数据图谱、数据目录、transformation、Profiles、AI 事件接入，以及通过 CLI、托管 MCP 服务器和 Terraform provider 管理 RudderStack 资源，内置 validate→dry-run→apply 等预检与恢复路径。提供 Skills CLI（npx）、Claude Code 插件市场命令、Cursor 目录安装与免安装的 AGENTS.md 模板四种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 七个插件覆盖 CLI、MCP、Terraform、Profiles、AI events、Lookout 等工具面
- npx skills add 一条命令安装到 Claude Code、Cursor、Cline、OpenCode 等 40+ 代理
- 托管 MCP 服务器经浏览器登录鉴权，token 不写入配置文件
- 提供免安装的 AGENTS.md 单文件模板与端到端示例工程

## 适用场景

- 在应用中从零设计并实施 RudderStack 事件埋点体系
- 用 AI 代理以 validate→dry-run→apply 流程管理 RudderStack 资源即代码
- 生成类型安全客户端并校验 AI 事件是否符合规范

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A Claude Code plugin **marketplace** and Agent Skills collection that teaches your AI coding agent how to drive eve
> L19: One marketplace (`rudder-agent-skills`) bundling seven plugins, plus `rudderstack-skills`, an umbrella that install

## 星数曲线

```mermaid
xychart-beta
    title "rudderlabs/rudder-agent-skills 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d311874d97e8` · [字段定义](../../DATASET.md)*
