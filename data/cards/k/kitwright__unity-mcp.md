# kitwright/unity-mcp

⭐ 44 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kitwright/unity-mcp) · [官网](https://kitwright.dev/) · 个人维护

**让 AI 客户端通过 MCP 操作 Unity 编辑器的服务器**

以 Unity 包形式安装的编辑器内 MCP 服务器，使支持 MCP 的 AI 客户端（Claude Code、Cursor、LM Studio、Windsurf、Codex、VS Code Copilot 等）在运行中的 Unity 项目里执行场景创建、脚本生成、Play Mode 控制、输入模拟、性能分析与编辑器自动化。核心机制为 execute_code 内存 C# 执行工具，默认 core 工具配置精简暴露列表，内置一键客户端配置写入 19 个目标的 MCP 配置，Broker 模式在脚本重编译后保持连接。仅限编辑器使用，不为构建后的游戏添加运行时组件；安全检查非沙箱，客户端可通过参数关闭。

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

- execute_code 内存 C# 执行为优先工具，支持自动 Undo 与结构化日志
- 一键客户端配置写入 19 个 MCP 目标（Claude Code/Cursor/Codex 等）
- Broker 模式跨脚本重编译与 Play Mode 域重载保持连接
- 热重载引擎通过方法 detour 应用代码修改（仅 Windows Editor + Unity 6000.3 测试）

## 适用场景

- 用一句自然语言让 AI 客户端在 Unity 中搭建场景、脚本与 UI
- AI 驱动 Play Mode 模拟键鼠输入并截图验证行为
- 在编辑器中让 AI 查询项目状态、编译检查与运行测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: KitWright MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor
> L18: Describe your game in one sentence — your AI assistant builds it in Unity through KitWright MCP for Unity's built-i
> L189: - The package defaults to the `core` MCP tool profile to reduce tool-list noise for AI clients. `core` exposes a c

## 星数曲线

```mermaid
xychart-beta
    title "kitwright/unity-mcp 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-27"]
    y-axis "stars" 41 --> 45
    line [42, 43, 42, 43, 44, 44]
```

2026-11-28 42 → 2026-12-27 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `12498d8cf8a5` · [字段定义](../../DATASET.md)*
