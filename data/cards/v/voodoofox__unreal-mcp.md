# voodoofox/unreal-mcp

⭐ 10 · C++ · MIT · 推送 2026-06-22 · [GitHub](https://github.com/voodoofox/unreal-mcp) · [官网](https://www.flatvoxel.com/) · 个人维护

**让 AI 助手通过 MCP 控制虚幻引擎编辑器的插件与服务器**

由 C++ Unreal 插件（内置 TCP 服务器，端口 55557）加 Python MCP 服务器组成：AI 助手经 Model Context Protocol（JSON-RPC over stdio）以自然语言操作 Unreal Editor，覆盖 Actor 管理、Blueprint 创建与图表编辑、材质、Niagara VFX、UMG、动画、音频、DataTable、行为树等 11 类 150+ 工具，另提供 run_python_in_unreal 通用 Python 执行。要求 Unreal 5.5+ 与 Python 3.12+，通过复制插件到项目并编译，或在示例项目中构建后使用。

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

- 150+ 工具覆盖 11 类编辑器操作，Niagara VFX 达 73 条命令
- C++ 命令处理器与 Python bridge 两层实现，加工具可免 C++ 重编译
- 支持 Claude Code/Claude Desktop/Cursor/Windsurf 等 MCP 客户端配置
- run_python_in_unreal 可执行任意编辑器内 Python

## 适用场景

- 用自然语言让 AI 生成与调整 Niagara 特效
- 让 AI 助手创建蓝图、编辑蓝图图表与材质
- 批量管理关卡中的 Actor 与检查资产

## 场景标签

 · 领域:游戏开发/AI 工具集成

## 证据(README 行号)

> L9: **Control Unreal Engine from AI assistants via the Model Context Protocol**
> L11: Unreal MCP lets AI assistants (Claude Code, Cursor, Windsurf, Claude Desktop) control the Unreal Editor through nat
> L42:     | MCP Protocol (JSON-RPC over stdio)
> L47: - **C++ command handlers** - native performance for blueprint graphs, materials, Niagara, actors

## 星数曲线

```mermaid
xychart-beta
    title "voodoofox/unreal-mcp 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `85a5e4d7475c` · [字段定义](../../DATASET.md)*
