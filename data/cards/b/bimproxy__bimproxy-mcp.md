# bimproxy/bimproxy-mcp

⭐ 100 · C# · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bimproxy/bimproxy-mcp) · [官网](https://bimproxy.com) · 组织维护 · 中文 README

**把 Claude 等 AI 助手安全接入 Revit 的 MCP 服务器**

由 MCP 服务器与 Revit 插件组成的工具，让 AI 助手读取、建模并出图用户已打开的 Revit 模型，仅支持 Windows。默认对外发送前将人名、项目、客户与文件名替换为别名；写入操作需用户批准，可整体撤销并留有日志；运行时仅本地工作、无遥测。提供 190 个工具（默认列出 27 个，其余按需发现），通过 PowerShell 脚本或安装包部署，支持 Revit 2024–2027。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认匿名化：人名/项目/客户/文件名在离开 Revit 前替换为别名
- 190 个 MCP 工具（27 个常列，其余按需发现）
- 写入需批准、可撤销并记录日志
- 运行时仅本地，无遥测、无网络

## 适用场景

- 让 AI 助手在 Revit 中查询楼层、总览模型结构
- 通过对话逐步生成和修改 BIM 模型
- 在保护项目隐私的前提下让 AI 读取 BIM 数据

## 场景标签

 · 领域:建筑/工程/BIM 工具

## 证据(README 行号)

> L1: # BIMproxy – Autodesk Revit MCP server
> L15: An MCP server and Revit add-in that give AI assistants such as Claude safe, anonymized access to the Revit model yo
> L47: - **190 tools**, 27 always listed; the others are found on demand.

## 星数曲线

```mermaid
xychart-beta
    title "bimproxy/bimproxy-mcp 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 94 --> 100
    line [95, 97, 98, 99, 99]
```

2026-12-16 95 → 2027-01-02 99（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f2f7657cdc39` · [字段定义](../../DATASET.md)*
