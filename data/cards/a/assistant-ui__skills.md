# assistant-ui/skills

⭐ 34 · JavaScript · 推送 2026-12-25 · [GitHub](https://github.com/assistant-ui/skills) · [官网](https://assistant-ui.com) · 组织维护

**教编码 agent 用 assistant-ui 构建 AI 聊天界面的技能集**

为 Claude Code、Codex、Cursor 等编码 agent 提供 assistant-ui 技能包，每个技能为 SKILL.md 并附 references/ 细节，覆盖从 CLI 安装、后端接入（AI SDK、LangGraph、LangChain 等）、样式组件与原语、Markdown/语音/工具调用/MCP、到 Vue/Svelte/React Native 等多框架与可观测性内容。通过 npx skills add 安装，可整体或按 --skill 单装；另提供 check-skills 脚本校验技能中的代码块可编译、链接与 API 有效。技能仅描述 0.16 版本线，旧版本内容归入 /update。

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

- 16+ 个技能覆盖安装、后端接入、组件、运行时、MCP、多框架
- npx skills add 支持整体安装或 --skill 单装
- check-skills 脚本编译 ts/tsx/vue/svelte 代码块并拒绝已退役 API
- assistant-ui 仓库以 commit 固定引用本技能集用于文档与 agent

## 适用场景

- 让编码 agent 在新项目中正确使用 assistant-ui 搭建聊天界面
- 按需加载单个技能处理 Markdown 渲染、MCP 集成或语音附件
- 维护 assistant-ui 技能文档并自动化校验代码示例

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Agent skills that teach Claude Code, Codex, Cursor, and other coding agents to build AI chat interfaces with assista
> L31: |`/assistant-ui`|Overview: how the parts fit together, choosing a runtime and packages, and which skill to use|

## 星数曲线

```mermaid
xychart-beta
    title "assistant-ui/skills 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-23", "2027-01-01"]
    y-axis "stars" 29 --> 35
    line [30, 31, 32, 33, 34, 34]
```

2026-12-03 30 → 2027-01-01 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ba73c3687783` · [字段定义](../../DATASET.md)*
