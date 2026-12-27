# embedded-society/altium-designer-mcp

⭐ 115 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/embedded-society/altium-designer-mcp) · [官网](https://github.com/embedded-society/altium-designer-mcp) · 组织维护

**让 AI 助手读写 Altium 元件库的 MCP 服务器**

一个 MCP 服务器，为 Claude Code、Claude Desktop、Cursor 等 MCP 客户端提供读写 Altium Designer `.PcbLib`（封装）与 `.SchLib`（符号）二进制库文件的文件 I/O 与图元放置工具，共 35 个工具。设计分工为：AI 负责工程推理（IPC-7351B 计算、数据手册解读），工具负责文件读写、图元放置与 STEP 模型附着，因此 AI 可创建任意元件而非仅预编程封装类型。提供读/写、检查/渲染、差异比较、原位编辑、备份恢复与库合并、导入导出、校验修复等操作，带自动备份机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个 MCP 工具，覆盖 .PcbLib/.SchLib 的读取、写入、编辑、比较与合并
- AI 负责工程推理、工具负责二进制文件 I/O 的分工架构
- 支持自动备份与恢复、库校验与孤儿数据修复
- 提供 Linux/macOS/Windows 预编译二进制与 Docker 镜像

## 适用场景

- 用 MCP 客户端 AI 助手自动生成 IPC-7351B 封装
- 批量更新、重命名或合并既有 Altium 元件库
- 比较两个库文件差异并修复损坏数据

## 场景标签

 · 领域:EDA/电子设计自动化工具

## 证据(README 行号)

> L10: An MCP server that gives AI assistants (Claude Code, Claude Desktop, Cursor, Antigravity, VS Code Copilot — any MCP
> L38: |Reading/writing Altium files|This tool|
> L78: The server exposes **35 tools**, working on both `.PcbLib` (footprints) and

## 星数曲线

```mermaid
xychart-beta
    title "embedded-society/altium-designer-mcp 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 98 --> 114
    line [99, 101, 102, 103, 104, 103, 104, 105, 106, 111, 112, 113, 113]
```

2026-11-28 99 → 2026-12-27 113（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2447b26e863d` · [字段定义](../../DATASET.md)*
