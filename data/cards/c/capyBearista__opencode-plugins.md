# capyBearista/opencode-plugins

⭐ 11 · MDX · MPL-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/capyBearista/opencode-plugins) · [官网](https://github.com/capybearista/opencode-plugins/) · 个人维护

**为 OpenCode 终端编码代理提供独立安装的功能增强插件集**

面向 OpenCode（AI 编码终端工具）用户的插件集合，各插件独立发布、按需安装，通过在 opencode.json / cli.json 中添加 npm 包完成配置。功能包括：调用第二模型对 agent 工作进行审查的 Auto Advisor、发货前的对抗性代码评审、TUI 侧边栏内存监控、双击 Esc 打开会话时间线、跨 AI 编码工具共享 agent/命令配置的 .agents/ 目录加载器、持久化输出风格切换等。仓库同时兼容 OpenCode V2 与 V1，部分插件仅支持其中一版；开发用 Bun 与 Turborepo 管理的 monorepo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个插件独立发布为 npm 包，按需安装，无需捆绑安装
- Auto Advisor 让第二模型在关键节点审查 agent 工作，不修改系统提示以保持提示缓存
- Adversarial Review 提供双评审器，支持工作区变更、提交、分支与 PR 的结构化发现
- Agents Loader 通过 .agents/ 目录约定与托管符号链接跨 AI 编码工具复用配置

## 适用场景

- 给 OpenCode 里的编码 agent 加一道独立模型审查
- 在终端界面监控 OpenCode 及 MCP 服务器、语言服务器的内存占用
- 在多个 AI 编码工具之间复用同一套 agent 与命令配置
- 发货前让干净上下文的评审器检查代码正确性与安全风险

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: **No bundle required.** Each plugin is independently published and installable. Pick the ones that improve your wor
> L127: Install only the plugins you want by adding their npm packages to your OpenCode configuration.
> L129: OpenCode V2 separates **server plugins** from **TUI plugins**. They use different configuration files.

## 星数曲线

```mermaid
xychart-beta
    title "capyBearista/opencode-plugins 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bcee344a14f3` · [字段定义](../../DATASET.md)*
