# gulagala001/oh-my-dsh

⭐ 53 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/gulagala001/oh-my-dsh) · [官网](https://gulagala001.github.io/oh-my-dsh/) · 个人维护 · 中文 README

**DSH 的增强插件：上下文压缩、记忆与多智能体工作台**

面向 DeepSeek Harness（DSH）的一体化增强插件，通过插件页粘贴发布包安装。功能包括：工具结果精简与增量读取的上下文优化、自动压缩、分会话/项目/全局三级的 Dream 记忆、Workflow 与 Agent Team 多智能体、OpenCU 浏览器与电脑操作、会话撤回回退、七套外观主题与可导入导出的人格预设，以及 Skill/MCP/命令/Hooks 的统一扩展管理。依赖 DSH 0.2.2 系列（rc.3–rc.5）与 Node.js 24.9.0+，模型沿用 DSH 内已配置的。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上下文优化：工具结果去重、文件二次读取仅发变化部分，可按行号回查原文
- Dream 记忆按会话/项目/全局三级整理，新会话可延续
- Ultra 多智能体：Workflow、Agent Team 与自由协作三种模式
- OpenCU 支持 AI 读网页、填表与操作桌面应用，DSH 桌面版可内嵌浏览器画面

## 适用场景

- 在 DSH 里跑长任务时省 Token 并保留任务上下文
- 让 AI 代为操作浏览器填表或桌面应用
- 按日期、模型、会话统计 Token 与费用
- 统一管理 Skill、MCP、命令和 Hooks 而不手改配置文件

## 场景标签

`多智能体` `Agent 记忆` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  更顺手的 DSH 工作台，更连贯的长任务。 DeepSeek Harness 插件
> L20: **需要：** DSH 和 Node.js **24.9.0+**。DSH 0.2.2 系列的 rc.3、rc.4、rc.5 都可以使用同一个包，其他版本也可以直接尝试。模型用你在 DSH 里配好的。

## 星数曲线

```mermaid
xychart-beta
    title "gulagala001/oh-my-dsh 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-19", "2026-11-23", "2026-11-30"]
    y-axis "stars" 39 --> 54
    line [43, 44, 45, 40, 50, 51, 52, 53, 53]
```

2026-10-28 43 → 2026-11-30 53（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `27707bb8a64d` · [字段定义](../../DATASET.md)*
