# kitwright/unity-mcp

⭐ 44 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kitwright/unity-mcp) · [官网](https://kitwright.dev/) · 个人维护

**让 AI 助手直接操作 Unity Editor 的 MCP 服务器**

MIT 许可的 Unity Editor MCP 服务器，通过内置于编辑器窗口启动的本地服务（默认 127.0.0.1:8765，Broker Mode 或直连 HTTP），让支持 MCP 的 AI 客户端在运行中的 Unity 工程内创建场景、生成脚本、模拟输入、截图校验和分析性能。核心是 execute_code 内存内 C# 执行工具（Roslyn 编译、编辑器线程运行），并提供 57 个模块的工具集、core/full 工具档位、一键写入 19 个客户端的 MCP 配置及热重载引擎。仅限 Editor 使用，不向构建产物添加运行时组件。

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

- execute_code 内存内 C# 执行：AI 直接调用 Unity Editor 与运行时 API，无需写文件到磁盘
- 一键 MCP 配置写入 19 个 AI 客户端（Claude Code、Cursor、Codex 等）
- core/full 工具档位控制暴露的工具清单，含 play mode 控制、输入模拟与截图 diff
- Broker Mode 跨脚本重编译与 domain reload 保持连接，附热重载引擎

## 适用场景

- 用一句话让 AI 助手在 Unity 里生成完整游戏场景与脚本
- AI 驱动 play mode 模拟键鼠输入并截图验证游戏行为
- 让 AI 客户端检查编译错误、控制台日志与性能数据后自动修复

## 场景标签

 · 领域:游戏开发/开发工具

## 证据(README 行号)

> L16: KitWright MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor
> L189: - The package defaults to the `core` MCP tool profile to reduce tool-list noise for AI clients. `core` exposes a c
> L223: `execute_code` is the heart of KitWright MCP for Unity. It lets an AI write a C# snippet, compile it through a Ros

## 星数曲线

```mermaid
xychart-beta
    title "kitwright/unity-mcp 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-18"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 42, 43, 44, 44]
```

2026-11-19 40 → 2026-12-18 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d4ac9290ebae` · [字段定义](../../DATASET.md)*
