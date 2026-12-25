# assistant-ui/skills

⭐ 34 · JavaScript · 推送 2026-12-24 · [GitHub](https://github.com/assistant-ui/skills) · [官网](https://assistant-ui.com) · 组织维护

**教编码 Agent 用 assistant-ui 构建 AI 聊天界面的技能包**

assistant-ui 官方提供的 Agent 技能集，供 Claude Code、Codex、Cursor 等编码 Agent 读取后构建 AI 聊天界面。按主题拆分为 22 个 SKILL.md 技能，覆盖运行时选择、后端接入、组件目录、工具调用与 MCP、流式协议、可观测性、多框架（Vue/Solid/Svelte/React Native/Ink）等；通过 npx skills add 安装，Agent 依描述自动加载或按名称调用。附校验脚本对代码块做编译与解析检查。面向 assistant-ui 0.16 版本线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 SKILL.md 技能，覆盖后端接入、组件、MCP、流式、可观测性等主题
- npx skills add 安装，支持 --skill 单独安装
- npx assistant-ui agent 可启动 Claude Code 并加载技能
- 校验脚本编译 ts/tsx/vue/svelte 代码块并拒绝已废弃 API

## 适用场景

- 用编码 Agent 快速搭建基于 assistant-ui 的聊天界面
- 为已有应用添加聊天侧边栏等 AI 交互功能
- 维护 assistant-ui 技能文档并校验代码示例

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Agent skills that teach Claude Code, Codex, Cursor, and other coding agents to build AI chat interfaces with assista
> L25: |`/assistant-ui`|Overview: how the parts fit together, choosing a runtime and packages, and which skill to use|
> L26: |`/setup`|Installing with the CLI and connecting a backend: AI SDK, LangGraph, LangChain, Google ADK, A2A, AG-UI, E

## 星数曲线

```mermaid
xychart-beta
    title "assistant-ui/skills 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 29 --> 35
    line [30, 31, 32, 33, 34, 34]
```

2026-11-26 30 → 2026-12-25 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `981fbacdc52d` · [字段定义](../../DATASET.md)*
