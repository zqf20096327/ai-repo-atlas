# JIGGAI/ClawRecipes

⭐ 102 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/JIGGAI/ClawRecipes) · [官网](https://clawkitchen.ai) · 组织维护

**为 OpenClaw 用户从 Markdown 配方一键搭建 agent 团队与工作流的插件**

ClawRecipes 是一个 OpenClaw 插件，CLI 优先、不依赖 UI。用户安装插件后，可通过命令从 Markdown 配方脚手架生成单个 agent 或团队，使用 dispatch→backlog→in-progress→testing→done 的文件式工单流转，并提供定时与审批门控的工作流运行器、市场配方安装和 ClawHub 技能安装。发布版本默认不自动开启对外发布副作用，需用户配置 outbound.post 或本地补丁。需要 Node.js 18+，Apache-2.0 许可，另有可选的 ClawKitchen UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Markdown recipes 脚手架生成 agent 与团队
- 文件优先的工单工作流（dispatch→backlog→in-progress→testing→done）
- 支持定时与审批门控的工作流运行器，含 LLM 节点与工具节点
- 附带 4 个可直接运行的工作流示例

## 适用场景

- 快速生成一套分工明确的 agent 团队并分配工单
- 用审批门控的工作流调度营销内容生成与发布
- 在磁盘上维护可持久化的工作产物而非应用内隐藏状态

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: ClawRecipes is an **OpenClaw plugin** for scaffolding agents, teams, and file-first workflows from Markdown recipes
> L31: - **agent scaffolding** (`openclaw recipes scaffold`)
> L133: - LLM nodes

## 星数曲线

```mermaid
xychart-beta
    title "JIGGAI/ClawRecipes 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 101 --> 104
    line [103, 102, 102]
```

2026-12-03 103 → 2027-01-01 102（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8bda22a27759` · [字段定义](../../DATASET.md)*
