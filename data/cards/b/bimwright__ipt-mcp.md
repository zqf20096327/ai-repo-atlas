# bimwright/ipt-mcp

⭐ 40 · C# · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bimwright/ipt-mcp) · [官网](https://bimwright.dev/ipt-mcp) · 组织维护 · 中文 README

**把 MCP AI 客户端接入本地 Inventor CAD 会话的 .NET 网关**

本地运行的 MCP stdio 网关，通过 .NET API 将 Claude、Codex、OpenClaw 等 MCP 客户端连接到 Autodesk Inventor 2022-2027 会话，本地传输不经云端。提供 155 个类型化工具（19 个工具集），覆盖参数化零件、装配检查、原生工程图、钣金、Excel 参数表、iPart、iLogic 规则与 Roslyn C# 脚本执行。支持 --read-only（仅 41 个只读工具）、--disable-send-code、PID 确认与输出预算等安全控制。仅支持 Windows，需 Inventor 主程序；2022-2023 版本仅构建验证、未实机验证。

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

- 155 个 MCP 工具覆盖零件/装配/工程图/钣金/iLogic/C# 脚本
- 本地环回 TCP 或命名管道传输，令牌认证，无云端中继
- --read-only 与 --disable-send-code 分级安全控制
- 支持 Inventor 2022-2027，含按年份的预构建 add-in

## 适用场景

- 用 AI 客户端对话式创建参数化零件并生成原生 Inventor 工程图
- 让 agent 检查装配 BOM、约束健康与干涉并输出间隙汇总
- 本地执行 C# 脚本自动化 Inventor 工作流
- 导出 STEP/STL/DXF 给下游 CFD 或 Revit 流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Inventor 2022-2027.
> L18: `ipt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Inventor add-in (STA marshaled)|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/ipt-mcp 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 28 --> 41
    line [29, 30, 31, 32, 33, 34, 35, 37, 38, 40, 40]
```

2026-12-04 29 → 2027-01-02 40（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ca089495704d` · [字段定义](../../DATASET.md)*
