# drobins25/craft

⭐ 87 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**给 Claude Code 用户的插件：先问产品问题再规划构建功能**

以 Claude Code 插件形式分发（marketplace 安装），在编码工作流中加入产品决策环节：将故事相关问题汇总到一个可交互 artifact 上供用户逐项选择；在用户批准前将 Claude 的 Write/Edit 工具门控为只读（Shell 不门控）；记录决策卡片并沉淀为 design tokens，在后续构建中自动读取；提供基于 playwright-cli 的浏览器自检（隐藏浏览器、一次登录）、worktree 并行构建、QA 发现自动入 bugs 列表等命令。仅对用 craft 初始化的项目生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Write Gate：批准前代码库只读，门控 Claude 的 Write/Edit 工具
- 问题汇总到单一 artifact，一次粘贴批量回答
- 决策记忆与 Taste Engine：批准的样式转为 design tokens
- 基于 playwright-cli 的隐藏浏览器自检与 worktree 并行构建

## 适用场景

- 在让 agent 动手前先敲定产品细节与交互取舍
- 让 Claude 自动点击真实页面做回归检查并记录 bug
- 在多个 worktree 中并行构建不同功能分支

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L34: claude plugin marketplace add drobins25/craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2027-01-01"]
    y-axis "stars" 73 --> 88
    line [74, 81, 85, 86, 87, 87]
```

2026-12-03 74 → 2027-01-01 87（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `eedc09bf28ef` · [字段定义](../../DATASET.md)*
