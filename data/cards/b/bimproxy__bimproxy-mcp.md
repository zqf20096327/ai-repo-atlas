# bimproxy/bimproxy-mcp

⭐ 98 · C# · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/bimproxy/bimproxy-mcp) · [官网](https://bimproxy.com) · 组织维护 · 中文 README

**MCP 服务器加 Revit 插件：让 AI 助手安全读取和编辑 BIM 模型**

BIMproxy 是一个 MCP 服务器与 Revit add-in 的组合，让 Claude 等 AI 助手安全访问本机打开的 Revit 模型：提供 154 个工具（27 个常驻，其余按需发现）覆盖构件、族、参数、视图、图纸、MEP、导出与分析，支持批量读取、按轴网布置及写入后的 Keep/Undo 审核流程。默认对人物、项目、文件名做匿名化替换，自由文本遮蔽并经离线 OCR 检查；工具带风险等级，大改动需用户批准，本地留存审计日志。仅限 Windows，需 Revit 2024–2027，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 154 个 MCP 工具，27 个核心工具常驻以保持工具列表精简
- 默认匿名化：人名/项目名/文件名替换为稳定别名，视图截图经离线 OCR 遮蔽检查
- 每次写入生成报告，Revit 窗口显示变更数并提供 Keep 与 Undo all
- 本地运行，运行时无遥测、无外联网络

## 适用场景

- 用自然语言查询 Revit 模型信息，如列出楼层、查找缺防火等级的门
- 让 AI 助手批量重命名图纸或按轴网放置墙体和房间
- 对 BIM 模型做审计检查而不暴露项目与客户敏感信息

## 场景标签

 · 领域:AEC/BIM 工具

## 证据(README 行号)

> L3: **An MCP server and Revit add-in that give AI assistants such as Claude safe, anonymized access to the Revit model y
> L15: - **154 tools, 27 always listed.** Elements, families, parameters, materials, views, sheets, schedules, rooms, MEP,
> L88: MCP client --stdio--> BIMproxy.Server --secure local pipe--> BIMproxy add-in in Revit

## 星数曲线

```mermaid
xychart-beta
    title "bimproxy/bimproxy-mcp 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 94 --> 99
    line [95, 97, 98, 98]
```

2026-12-16 95 → 2026-12-19 98（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `581841aaf2da` · [字段定义](../../DATASET.md)*
