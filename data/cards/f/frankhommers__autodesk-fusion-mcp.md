# frankhommers/autodesk-fusion-mcp

⭐ 43 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/frankhommers/autodesk-fusion-mcp) · 个人维护

**在 Fusion 内运行的 MCP 服务器，让 AI agent 操作 CAD 会话**

以 Autodesk Fusion 加载项形式运行的 MCP 服务器，AI 客户端通过 Streamable HTTP 连接本机 8765 端口驱动 CAD 会话。提供 14 个 MCP 工具：通用 Fusion API 调用、会话内执行 Python、视口读取/设置与截图、选中对象读取、脚本存取、API 文档检索等；另含选择标注系统，支持 claim/complete/release 的工作流与几何变更跟踪。仅用 Python 标准库与 Fusion SDK，无外部依赖。提供 Community Store、release zip、源码克隆三种安装方式，支持 Windows 与 macOS。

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

- 14 个 MCP 工具覆盖 API 调用、Python 执行、视口控制与脚本管理
- 原生实现 MCP Streamable HTTP，兼容多个协议版本客户端
- 选择标注系统支持 agent 认领工作流与几何变更状态跟踪
- 零外部依赖，仅用 Python 标准库与 Fusion SDK

## 适用场景

- 让 Claude Desktop 或 Cursor 等 MCP 客户端自动化操作 Fusion 建模
- 在 live CAD 会话中执行 AI 生成的 Python 脚本
- 用标注系统把选中几何体交给 agent 处理并跟踪后续编辑

## 场景标签

 · 领域:CAD/工程自动化

## 证据(README 行号)

> L3: Standalone MCP server that runs inside Autodesk Fusion (formerly Autodesk
> L19: - **14 dedicated MCP tools** -- each with a clean, focused schema for better

## 星数曲线

```mermaid
xychart-beta
    title "frankhommers/autodesk-fusion-mcp 星数(近 11 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-22", "2026-11-28", "2026-12-02"]
    y-axis "stars" 28 --> 44
    line [33, 35, 36, 37, 29, 39, 40, 41, 42, 43, 43]
```

2026-10-30 33 → 2026-12-02 43（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `7c2de2375c09` · [字段定义](../../DATASET.md)*
