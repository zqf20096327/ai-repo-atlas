# bimwright/ipt-mcp

⭐ 34 · C# · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/bimwright/ipt-mcp) · [官网](https://bimwright.dev/ipt-mcp) · 组织维护 · 中文 README

**将 AI 客户端经 MCP 接入本地 Autodesk Inventor CAD 会话的 .NET 网关**

本地 MCP stdio 网关，通过 Inventor 原生 .NET API 将支持 MCP 的 AI 客户端连接到本机 Autodesk Inventor 2022-2027 会话，无云端中继。提供 154 个类型化工具（19 个工具集），覆盖参数化零件、装配检查、原生工程图、Excel 参数表、钣金、iLogic 规则及 Roslyn C# 脚本执行。含 `--read-only`（40 个只读工具）、`--disable-send-code`、文档 PID 确认、输出预算等安全控制。安装依赖 Windows 与 Inventor 2022-2027；2022-2023 版本仅构建验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 154 个 MCP 工具覆盖零件/装配/工程图/钣金/iLogic/C# 脚本
- `--read-only` 与 `--disable-send-code` 工具级权限控制
- 本地回环传输（TCP/Named Pipe）带随机令牌认证，无云端中继
- ToolBaker 可将重复工作流固化为可复用工具

## 适用场景

- 用自然语言让 agent 生成参数化零件与装配模型
- 让 AI 检查装配体 BOM、约束健康度与干涉问题
- 通过 agent 自动创建 .idw 工程图并导出 PDF/DXF
- 在本地 Inventor 中运行 agent 编写的 C# 脚本（可开关控制）

## 场景标签

 · 领域:CAD 自动化/工程设计

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Inventor 2022-2027.
> L18: `ipt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Inventor add-in (STA marshaled)|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/ipt-mcp 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 35
    line [22, 23, 24, 26, 27, 28, 29, 30, 31, 32, 33, 34, 34]
```

2026-11-26 22 → 2026-12-25 34（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `819c4ea39208` · [字段定义](../../DATASET.md)*
