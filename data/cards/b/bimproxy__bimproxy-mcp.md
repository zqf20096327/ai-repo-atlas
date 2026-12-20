# bimproxy/bimproxy-mcp

⭐ 98 · C# · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/bimproxy/bimproxy-mcp) · [官网](https://bimproxy.com) · 组织维护

**把 Claude 等 AI 助手安全接入 Revit 的 MCP 服务器**

一个 MCP server 加 Revit 插件（add-in），让 Claude 等 AI 助手以安全、匿名化的方式访问当前打开的 Revit BIM 模型，可读取、建模与出图文档。默认匿名化：人名、项目、客户与文件名在数据离开 Revit 前被替换为别名；写入需用户批准，可撤销并有日志；运行时仅本地，无遥测。提供 190 个工具（27 个常驻列出）。仅支持 Windows，版本 0.4.0，Revit 2024–2027，尚未代码签名。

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

- MCP server + Revit add-in 双组件架构，连接 AI 助手与 Revit 模型
- 默认匿名化：人名/项目/客户/文件名出 Revit 前替换为别名
- 写入需批准、可撤销（Keep / Undo all）并有日志记录
- 190 个工具，27 个常驻，其余按需发现

## 适用场景

- 在 Claude Desktop 里对话式查看和修改 Revit BIM 模型
- 对不外泄项目信息有要求的建筑团队用 AI 辅助建模
- 让 AI agent 自动完成安装和配置流程

## 场景标签

 · 领域:建筑/工程/BIM 工具

## 证据(README 行号)

> L3: An MCP server and Revit add-in that give AI assistants such as Claude safe, anonymized access to the Revit model you
> L37: - **190 tools**, 27 always listed; the others are found on demand.

## 星数曲线

```mermaid
xychart-beta
    title "bimproxy/bimproxy-mcp 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 94 --> 99
    line [95, 97, 98, 98]
```

2026-12-16 95 → 2026-12-20 98（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4e62f49f3c97` · [字段定义](../../DATASET.md)*
