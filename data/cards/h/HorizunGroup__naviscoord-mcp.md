# HorizunGroup/naviscoord-mcp

⭐ 26 · C# · MIT · 推送 2026-12-10 · [GitHub](https://github.com/HorizunGroup/naviscoord-mcp) · [官网](https://horizunhub.com/apps/naviscoord-pro/) · 组织维护

**连接 Navisworks 与 AI 客户端的 BIM 协调 MCP 服务器**

由 Navisworks 原生插件与开源 MCP 服务器组成的 BIM 协调工具，运行于 Windows 工作站本地，提供 53 个工具供 ChatGPT Desktop、Claude Desktop、Claude Code、Codex 四类客户端调用，覆盖碰撞项排序、去重分组、根因假设、变更对比、工作包生成与带校验的写入回放。打包的本地服务器自带 Python 依赖，无需单独安装 Python、API key 或构建工具。开源版冻结于 1.1.2，仅支持 Navisworks Manage 2024–2026；后续功能在商业版 NavisCoord Pro 中继续开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个 MCP 工具：碰撞排序、去重分组、根因分析、变更对比、写入校验
- 四类客户端接入：ChatGPT Desktop / Codex / Claude Desktop / Claude Code
- 打包运行时自带 Python 依赖，无需 API key，仅回环 127.0.0.1 通信
- dry_run 预览、文档指纹检查与回读验证的写入机制

## 适用场景

- 在 Navisworks 中用自然语言分析碰撞检测结果并排定优先级
- 为协调会议生成工作包、责任分工与报告
- 将协调问题以带 ID 的交接文件传给 Revit / Power BI 下游工具

## 场景标签

 · 领域:建筑/工程/施工（AEC）/BIM 自动化

## 证据(README 行号)

> L31: NavisCoord pairs a native Navisworks add-in with an open-source MCP server. The engine runs on your Windows worksta
> L45: **53 tools. One server. Four clients.** Explore the tool guide.
> L64: Windows and a licensed **Autodesk Navisworks Manage 2024, 2025 or 2026** are required for live coordination. The st

## 星数曲线

```mermaid
xychart-beta
    title "HorizunGroup/naviscoord-mcp 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-20", "2026-12-22"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 25, 26, 26]
```

2026-11-23 21 → 2026-12-22 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e1bf56871e7e` · [字段定义](../../DATASET.md)*
