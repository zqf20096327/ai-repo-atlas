# botiverse/bottega

⭐ 240 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/botiverse/bottega) · [官网](https://www.npmjs.com/package/@botiverse/bottega) · 组织维护

**面向开发者与团队的多模型 agent 运行时：状态存于应用而非上下文**

一个 TypeScript 编写的 AI agent 运行时，核心机制是把 agent 状态保存在"应用"（文件、终端、聊天、笔记等窗口）中，上下文只是按需重绘的屏幕，因此无需压缩上下文。提供命令行（solve/list/render/serve 等）、桌面应用（pnpm 从源码构建）与被其他程序驱动的 headless 模式；应用可从仓库或 MCP 清单安装。通过 OpenRouter/Anthropic/OpenAI/Gemini API key 或已登录的 Codex CLI 接入模型。README 明示运行 shell 命令与改文件需在容器或一次性环境中执行，且 1.0 前接口可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 状态存于应用、上下文为可重绘屏幕，免除上下文压缩调用
- 支持命令行、桌面应用与 headless JSON 行协议三种运行形态
- 应用以代码或 agent-app.json 清单（CLI/MCP）形式发布安装
- 内置 render/windows/budget/trace/replay 等上下文检查与回放命令

## 适用场景

- 给项目文件夹或团队聊天下达一个长期任务让 agent 自主完成
- 以团队聊天形式跑多天协作任务，后续任务依赖前几天的结论
- 在另一个程序中通过 serve 协议驱动一个 agent 会话

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L31: bottega keeps none of the agent's state in the context. State lives in apps:
> L58: npm install -g @botiverse/bottega
> L74: list · delete · models       sessions here, and the providers and models on offer

## 星数曲线

```mermaid
xychart-beta
    title "botiverse/bottega 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 0 --> 261
    line [21, 165, 216, 221, 228, 229, 230, 233, 234, 235, 234, 235, 236, 238, 239, 240, 240]
```

2026-12-01 21 → 2026-12-30 240（+219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `8d40d8eba83f` · [字段定义](../../DATASET.md)*
