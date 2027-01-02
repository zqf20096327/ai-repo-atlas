# ONIONS-X/sceneguard-mcp

⭐ 3 · GDScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ONIONS-X/sceneguard-mcp) · [官网](https://onions-x.github.io/sceneguard-mcp/) · 个人维护

**Godot 4 场景只读审计的 MCP 服务器：查 UI 布局、信号与 NodePath 问题**

面向 Godot 4 项目的 MCP 服务器，提供三个只读工具：audit_scene 检查编辑器中打开的场景或运行中游戏的 UI 布局（溢出/重叠/遮挡/文本裁剪）、信号连接（目标或方法丢失）与 NodePath 指向缺失节点等问题；get_scene_tree 读取节点树，get_runtime_logs 读取运行时错误与警告。需配合 Godot 插件与运行时 autoload 建立实时连接，无法离线检查 .tscn 文件，不做任何编辑操作。以 npm 包分发，要求 Godot 4.3+ 与 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- audit_scene 输出 OVERFLOW/OVERLAP/CLICK_BLOCKED/TEXT_CLIPPED 等结构化问题码
- get_runtime_logs 通过运行时 bridge 读取 push_error/push_warning 等引擎日志（Godot 4.5+）
- 三个只读工具，无编辑、读文件、shell 或截图能力
- 支持编辑器场景与运行中游戏两种检查目标，多项目连接可按名称过滤

## 适用场景

- 在 Godot 编辑器或运行游戏中让 AI agent 审计 UI 布局问题
- 排查按钮点击无效：检查信号目标与方法是否存在
- 让 agent 读取节点树与运行时错误日志辅助调试

## 场景标签

 · 领域:游戏开发/调试工具

## 证据(README 行号)

> L3: SceneGuard MCP checks Godot 4 scenes for common UI and connection problems. Its `audit_scene` tool checks either the
> L32: SceneGuard needs the Godot addon and a live connection: open the editor with the plugin enabled, or run the game wi
> L38: - An MCP client that can run a local stdio server (OpenCode, Claude Desktop, Claude Code, Cursor, VS Code, and simi

## 星数曲线

```mermaid
xychart-beta
    title "ONIONS-X/sceneguard-mcp 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e739e037e3e1` · [字段定义](../../DATASET.md)*
