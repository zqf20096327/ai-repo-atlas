# kitwright/unity-mcp

⭐ 43 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kitwright/unity-mcp) · [官网](https://kitwright.dev/) · 个人维护 · 中文 README

**让 AI 编程助手直接操作 Unity 编辑器的 MCP 服务器**

以 Unity 包形式发布的 MCP 服务器，运行在 Unity Editor 内部（127.0.0.1:8765），通过内置工具让外部 AI 客户端完成场景创建、脚本生成、运行时验证、输入模拟、性能分析与编辑器自动化，共覆盖 57 个模块。核心是 execute_code 工具：经 Roslyn 在内存中编译 C# 片段并在编辑器线程执行，无需写盘。提供 core/full 两档工具暴露配置、一键写入 19 个客户端的 MCP 配置、默认开启的安全检查与文件系统守卫。仅限编辑器使用，不向构建后的游戏添加运行时组件；文档明确其安全机制不构成沙箱或安全边界。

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

- execute_code 在内存中编译并运行 C#，暴露完整 Unity Editor API
- Broker 模式在脚本重编译与 Play Mode 域重载间保持连接
- 一键为 19 个 MCP 客户端写入配置，支持项目级技能安装
- 57 个模块的内置工具与 instanceId 链式调用

## 适用场景

- 用一句话让 AI 助手在 Unity 中搭建游戏场景与逻辑
- AI 驱动的 Play Mode 输入模拟与截图验证
- AI 执行编辑器自动化任务并检查编译与日志

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: KitWright MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor
> L189: - The package defaults to the `core` MCP tool profile to reduce tool-list noise for AI clients. `core` exposes a c
> L202: - **Single Unity Package** — No extra approval UI, no external daemon to click through, and no Python requirement 

## 星数曲线

```mermaid
xychart-beta
    title "kitwright/unity-mcp 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 32 --> 44
    line [33, 36, 37, 38, 40, 41, 42, 43, 42, 43, 43]
```

2026-11-07 33 → 2026-12-07 43（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `aa79ad0d26a8` · [字段定义](../../DATASET.md)*
