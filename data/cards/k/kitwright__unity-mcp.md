# kitwright/unity-mcp

⭐ 43 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kitwright/unity-mcp) · [官网](https://kitwright.dev/) · 组织维护 · 中文 README

**让 AI 编码助手在 Unity 编辑器内操作场景、脚本与运行时的 MCP 服务器**

MIT 许可的 Unity Editor MCP 服务器，运行于 Unity 2022.3+，仅作用于编辑器，不向构建后的游戏添加运行时组件。提供场景创建、脚本生成、Play Mode 控制、输入模拟、截图与性能分析、日志检查等 MCP 工具（57 个模块），以 `execute_code` 内存 C# 执行为核心；默认监听 127.0.0.1:8765，Broker Mode 用 Unity 自带 Mono 维持跨域重载的连接。通过 UPM Git URL、OpenUPM 或 Asset Store 安装，内置对 19 个客户端的一键配置。README 明示 `execute_code` 的安全检查可被客户端参数关闭，不构成安全边界。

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

- `execute_code` 内存 C# 执行：Roslyn 编译、不写文件、不触发域重载
- 内置工具覆盖场景编辑、Play Mode 自动化、输入模拟、截图对比与性能分析（57 模块）
- 一键写入 19 个 MCP 客户端的配置项，含 core/full 工具暴露档位
- 默认开启 `execute_code` 安全检查与文件系统守卫（README 说明可被跳过）

## 适用场景

- 用一句话描述游戏需求，让 AI 客户端在 Unity 中生成场景、脚本与 UI
- AI 代理在 Play Mode 中模拟键鼠输入并截图验证行为
- 让 AI 读取项目上下文、编译状态与日志后自动化编辑器操作

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `437314791792` · [字段定义](../../DATASET.md)*
