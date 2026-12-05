# embedded-society/altium-designer-mcp

⭐ 103 · Rust · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/embedded-society/altium-designer-mcp) · [官网](https://github.com/embedded-society/altium-designer-mcp) · 组织维护

**MCP 服务器：让 AI 助手读写 Altium Designer 元件库文件**

一个 MCP 服务器，为 AI 助手提供 Altium Designer .PcbLib（封装）与 .SchLib（符号）库文件的读写与基元放置工具。分工机制：AI 负责 IPC-7351B 计算、封装布局与数据手册解读等工程决策，本工具负责读写 Altium 二进制 OLE 文件、放置基元与附着 STEP 模型。共暴露 34 个工具，覆盖读取、编辑、比对、备份恢复、库合并/校验/修复等。面向使用 MCP 客户端（Claude Code、Cursor 等）并构建 Altium 元件库的工程师。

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

- 34 个 MCP 工具，操作 .PcbLib 与 .SchLib 两种库文件
- AI 与工具分工：AI 做工程决策，工具做文件 I/O
- 支持任意封装/符号创建，不限于预编程封装类型
- 自动备份与恢复、库校验与修复、批量更新

## 适用场景

- 让 AI 根据数据手册自动生成 Altium 封装与符号库
- 批量重命名、更新或合并现有元件库
- 校验并修复库文件中的孤立数据
- 在 CI 容器中生成库文件到挂载目录

## 场景标签

 · 领域:EDA/电子设计自动化

## 证据(README 行号)

> L10: An MCP server that gives AI assistants (Claude Code, Claude Desktop, Cursor, Antigravity, VS Code Copilot — any MCP
> L38: |Reading/writing Altium files|This tool|
> L78: The server exposes **34 tools**, working on both `.PcbLib` (footprints) and

## 星数曲线

```mermaid
xychart-beta
    title "embedded-society/altium-designer-mcp 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 83 --> 104
    line [88, 84, 91, 92, 93, 94, 95, 96, 97, 99, 101, 102, 103, 103]
```

2026-11-02 88 → 2026-12-05 103（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6874c802ce50` · [字段定义](../../DATASET.md)*
