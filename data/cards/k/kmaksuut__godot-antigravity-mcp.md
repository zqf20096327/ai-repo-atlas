# kmaksuut/godot-antigravity-mcp

⭐ 4 · GDScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/kmaksuut/godot-antigravity-mcp) · 个人维护

**面向 Godot 4 的 MCP 服务器，让 AI 代理实时编辑与调试游戏项目**

以 Godot 插件形式内嵌原生 C++ WebSocketPeer 服务器，并配套零依赖的 Node.js 18+ MCP 服务器，专为 Google Antigravity 构建。提供 49 个 MCP 工具、5 个资源与 4 个提示，覆盖场景树实时编辑、原子撤销重做、桌面运行时试玩（读 FPS/内存、注入输入）、Android ADB 部署与调试（logcat/屏幕截图/输入注入）、本地知识库错误修复召回与项目诊断。要求 Godot 4.3+ 与 Node.js 18+，无需编译与 Python。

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

- 49 个 MCP 工具：编辑器操作、运行时试玩、Android ADB、跨项目记忆
- 内嵌原生 WebSocket 服务器（127.0.0.1:6572），零依赖、无需编译
- 一键配置 Antigravity 插件并自动检测启动
- 错误自动检索本地 KNOWLEDGE_BASE.md 返回建议修复

## 适用场景

- 在 Antigravity 中通过对话实时编辑 Godot 场景与脚本
- 运行游戏时让 AI 代理检查帧率、修改场景树并注入输入
- 部署 APK 到 Android 设备/模拟器并解析崩溃与 ANR 日志
- 对项目做健康诊断并召回历史错误修复记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Real-time WebSocket JSON-RPC 2.0 Bridge, Smart Project Brain, Live Runtime Playtester & Direct Android ADB Debugger
> L16: Traditional Godot MCP bridges rely on slow HTTP polling, external Python/npm builds, or blind file editing. **Godot
> L33: Requires **Godot 4.3+** and **Node.js 18+** (no `npm install`, no Python, no compilation).

## 星数曲线

```mermaid
xychart-beta
    title "kmaksuut/godot-antigravity-mcp 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aead582fd6d0` · [字段定义](../../DATASET.md)*
