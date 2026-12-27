# eric861129/Workflow-skill-router

⭐ 18 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/eric861129/Workflow-skill-router) · [官网](https://huangchiyu.com/Workflow-skill-router/) · 个人维护 · 中文 README

**为 Claude Code 和 Codex 定义可复用工作流路由的插件**

面向 Claude Code 与 Codex 的开源插件：用户以配置文件（Skill Tree / Routing Profile）定义各阶段应由哪个 Skill 主导，路由器在任务开始前选择主 Skill 并只附加该阶段所需支持，展示计划、征求同意、记录计划与实际使用。本地运行时使用确定性规则做工作分类与配置匹配，不调用模型。提供 Plugin+MCP 与纯 Skill 两种安装模式，含安装验证命令与基准脚本。作者自己说明单一运行、探索性结果，未证明代码质量提升。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以配置定义工作流，路由计划与实际 Skill 使用可对照检查
- 本地确定性规则路由，不安装 Skill、不选模型、不授部署权限
- Runtime Capability Discovery 区分已安装与实际可用能力
- 默认仅暴露 7 个 MCP 工具以减少 token 占用

## 适用场景

- 团队多个 Skill 重叠时统一规定各阶段主导 Skill
- 按规划-实现-验证阶段做分别的路由与完成检查
- 跨项目恢复带依赖关系的中断工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Workflow Skill Router is an open-source Plugin for Claude Code and Codex. Before your agent starts work, it picks t
> L89: The local runtime uses deterministic rules for work classification and profile matching. It does not install or act

## 星数曲线

```mermaid
xychart-beta
    title "eric861129/Workflow-skill-router 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-28 18 → 2026-12-27 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fc60d113205d` · [字段定义](../../DATASET.md)*
