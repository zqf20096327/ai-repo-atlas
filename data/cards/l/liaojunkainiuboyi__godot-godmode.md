# liaojunkainiuboyi/godot-godmode

⭐ 4 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/liaojunkainiuboyi/godot-godmode) · 个人维护 · 中文 README

**面向 Godot 4 游戏开发的 MCP 服务器，让 AI Agent 操作引擎**

以 MCP 服务器形式提供的 Godot 4.4-4.8 开发工具链：通过 Node.js 22+ 或可选 Go 原生宿主运行，暴露 23 个工具/202 个操作（或紧凑搜索模式的 2 个工具），覆盖编辑器事务性修改、运行期脚本热更、GDScript/C# 的 LSP 与 DAP 调试、多实例并发试玩（最多 50 实例）、输入录制回放、Blender 资产往返及 Web/桌面/APK 导出。要求本机安装 Godot；支持 Windows/Linux/macOS 便携包或源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 工具/202 操作，可切换为 2 工具的紧凑搜索模式以减少上下文占用
- 最多 50 个并发运行实例，隔离端口 7950-7999
- GDScript/C# 断点调试（DAP）与运行期脚本热更、语法错误回滚
- Blender 实时往返与 Web/桌面/APK 一键导出

## 适用场景

- 让 AI Agent 直接在 Godot 项目中执行编辑、调试与出包
- 多实例并发自动化试玩与像素差回归检查
- 在 Blender 与 Godot 之间做实时资产往返

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L70: [AI Agent: Antigravity / Codex / Claude Code / Cursor]
> L72:         ▼  MCP stdio (Node.js or Native Go Host) / Unified CLI (exit codes: 0 ok | 2 invalid args | 6 engine fault)
> L85: - **Godot 4.4.1 – 4.8** (Standard GDScript build; optionally Godot .NET + dotnet/OmniSharp/NetCoreDbg for C# debugg

## 星数曲线

```mermaid
xychart-beta
    title "liaojunkainiuboyi/godot-godmode 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `86fe633cc9cd` · [字段定义](../../DATASET.md)*
