# folke/zaly

⭐ 147 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/folke/zaly) · [官网](https://zaly.dev) · 个人维护

**面向开发者的可扩展编码 agent 终端工具**

zaly 是一款终端内运行的编码 agent 工具，主打长时会话支持：会话可快速恢复（instant resume），支持消息树回看与全量会话搜索，即使上下文经历压缩与屏蔽仍可检索。通过 TypeScript 插件扩展 agent 与 UI，可添加工具、动作、实时组件、工具渲染器与覆盖层；命令模板与 skills 支持可复用工作流。使用终端原生滚动回放浏览转录，支持流式 Markdown 与代码高亮；长时后台工具可让出会话。支持会话中切换模型、权限规则控制工具访问，`zaly -p` 用于非交互脚本调用。OS 级沙箱仅限 Linux/macOS。以 npm monorepo 多包形式发布。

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

- TypeScript 插件可扩展 agent 工具、动作与 UI 组件
- 长会话快速恢复，压缩后仍可搜索全量会话（/tree）
- 会话中切换模型，权限规则控制工具访问
- zaly -p 非交互调用并指定输出格式

## 适用场景

- 在终端里用编码 agent 处理长时间运行的任务
- 通过 TypeScript 插件为 agent 添加自定义工具与界面
- 用脚本方式以固定输出格式批量调用 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L57: |`@zaly/cli`|The `zaly` terminal app: composer, actions, sessions, providers, permissions, and TUI wiring.|
> L59: |`@zaly/ai`|Provider/model abstraction: auth, streaming, content, tools, validation, and model metadata.|
> L31: - **Extend the agent and its UI** — TypeScript plugins can add tools, actions,

## 星数曲线

```mermaid
xychart-beta
    title "folke/zaly 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 142 --> 148
    line [143, 144, 145, 147]
```

2026-12-14 143 → 2026-12-19 147（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3b9a95a137e7` · [字段定义](../../DATASET.md)*
