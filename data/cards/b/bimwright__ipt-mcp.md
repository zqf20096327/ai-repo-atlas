# bimwright/ipt-mcp

⭐ 34 · C# · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/bimwright/ipt-mcp) · [官网](https://bimwright.dev/ipt-mcp) · 个人维护

**连接 AI 客户端与本地 Autodesk Inventor 的 MCP 网关（155 工具）**

本地运行的 .NET MCP stdio 网关加进程内 Inventor 插件，通过 Inventor 原生 .NET API 把 MCP 客户端接入本地 CAD 会话：建模参数化零件、装配与校验、原生工程图、钣金、iLogic 规则与 Roslyn C# 脚本，全部本地传输不经云端。提供 --read-only、--disable-send-code、文档锁定等安全控制。仅支持 Windows 上的 Inventor 2022-2027，2022-2023 仅为构建验证。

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

- 155 个类型化工具覆盖 19 个工具集（含 41 个只读工具）
- 本地回环 TCP/命名管道传输，令牌认证，无云端中继
- 支持参数化建模、装配校验、工程图、钣金、iLogic 与 C# 脚本
- 提供 Windows 安装包、PowerShell ZIP 与源码构建三种安装方式

## 适用场景

- 让 Claude 等 AI 客户端直接操作本地 Inventor 建模与出图
- 用自然语言检查装配 BOM、干涉与约束健康度
- 自动化生成 .idw/.dwg 工程图并导出 PDF/STEP/STL

## 场景标签

 · 领域:CAD/工程软件自动化

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Inventor 2022-2027.
> L18: `ipt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L27: |MCP protocol|MCP stdio (Tools, Prompts, explicit permission annotations, response budgets)|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c1d9f7b87f5f` · [字段定义](../../DATASET.md)*
