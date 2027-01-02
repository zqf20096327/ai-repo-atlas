# bimwright/nwd-mcp

⭐ 19 · C# · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/bimwright/nwd-mcp) · [官网](https://bimwright.dev/nwd-mcp) · 组织维护 · 中文 README

**连接 AI 客户端与本地 Navisworks 的 MCP 网关**

本地 MCP 网关，通过 Navisworks 原生 .NET API 将支持 MCP 的 AI 客户端接入本机 Autodesk Navisworks Manage 2022-2027 会话。提供 45 个类型化工具（15 个工具集），覆盖模型树与属性查询、选择集与搜索集、视点与可见性、文件合并、碰撞检测，以及 UI 线程上的 Roslyn C# 脚本执行与 ToolBaker 工具固化。支持 --read-only 只读模式（28 个工具）、PID/文档确认、回环 TCP 32 字节令牌认证等安全控制。仅支持 Windows 上的 Navisworks Manage（不含 Freedom/Simulate）。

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

- 45 个 MCP 工具覆盖模型查询、选择集、视点、碰撞检测与 C# 脚本
- --read-only 模式保留 28 个只读工具，写操作需 PID 与文档确认
- 本地回环 TCP NDJSON 传输，无云中继
- ToolBaker 可将重复工作流固化为经过验证的工具

## 适用场景

- 用 AI 客户端查询和汇总 BIM 协调模型信息
- 通过自然语言运行碰撞测试并汇报结果
- 让 AI 代理检查视点、隐藏/恢复模型项并保存审查记录

## 场景标签

 · 领域:建筑/工程/BIM 自动化

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Navisworks Manage 2022-2027.
> L18: `nwd-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/nwd-mcp 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 20
    line [11, 12, 13, 14, 15, 16, 19, 19]
```

2026-12-04 11 → 2027-01-02 19（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d5a6b0334315` · [字段定义](../../DATASET.md)*
