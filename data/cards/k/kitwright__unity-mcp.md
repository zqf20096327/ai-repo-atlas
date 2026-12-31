# kitwright/unity-mcp

⭐ 46 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kitwright/unity-mcp) · [官网](https://kitwright.dev/) · 个人维护 · 中文 README

**面向 Unity 开发者的编辑器 MCP 服务器，让 AI 客户端操作 Unity 工程**

KitWright MCP for Unity 是一个 MIT 许可的 Unity Editor MCP 服务器，使 Claude Code、Cursor、LM Studio、Windsurf、Codex、VS Code Copilot 等 AI 客户端能在运行中的 Unity 工程内执行操作：场景创建、脚本生成、运行时验证、输入模拟、性能分析与编辑器自动化。以 Unity 包（UPM Git URL / OpenUPM / Asset Store）分发，默认使用本地 Broker 模式保持跨域重载连接，提供 core/full 两种工具暴露配置与一键客户端配置写入。仅作用于编辑器，不为构建后的游戏添加运行时组件；`execute_code` 的安全检查非沙箱，客户端可传参绕过。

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

- 内置工具覆盖场景编辑、Play Mode 控制、输入模拟、截图与性能分析
- 以 `execute_code` 为核心的内存内 C# 执行工具，带默认开启的安全检查与文件系统守卫
- Broker 模式在脚本重编译与域重载后保持连接，可回退直接 HTTP
- 一键为 19 个 MCP 客户端写入配置，Hot Reload 引擎可在不打断域的情况下应用代码修改

## 适用场景

- 用一句自然语言描述让 AI 客户端在 Unity 中搭建场景、脚本与 UI
- 通过 MCP 会话进入 Play Mode 模拟输入并验证游戏行为
- 在 AI 辅助工作流中检查编译错误、日志与性能数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: KitWright MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor
> L83: **Broker Mode** is the default transport. It runs a tiny local broker with Unity's bundled Mono, keeps the same `12
> L189: - The package defaults to the `core` MCP tool profile to reduce tool-list noise for AI clients. `core` exposes a c

## 星数曲线

```mermaid
xychart-beta
    title "kitwright/unity-mcp 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 41 --> 47
    line [43, 42, 43, 44, 45, 46, 46]
```

2026-12-02 43 → 2026-12-31 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `11d2cf2e286b` · [字段定义](../../DATASET.md)*
