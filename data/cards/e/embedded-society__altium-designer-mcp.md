# embedded-society/altium-designer-mcp

⭐ 116 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/embedded-society/altium-designer-mcp) · [官网](https://github.com/embedded-society/altium-designer-mcp) · 组织维护

**让 MCP AI 助手读写 Altium 元件库的 MCP 服务器**

一个 MCP 服务器，向 Claude Code、Claude Desktop、Cursor 等 MCP 客户端提供对 Altium Designer .PcbLib/.SchLib 二进制文件的读写与图元放置工具，共 35 个工具，覆盖读取/写入/比对/就地编辑/组件管理/库合并导出/备份恢复。分工为 AI 负责工程决策（如 IPC-7351B 计算），本工具负责文件 I/O。提供 Linux/macOS/Windows 预编译二进制、Docker 容器与 cargo 源码构建，Linux 需 glibc 2.34+。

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

- 35 个 MCP 工具，覆盖 .PcbLib/.SchLib 的读写、比对、编辑与备份恢复
- 支持 PcbLib 焊盘/过孔/走线等与 SchLib 引脚/多边形等图元类型
- 库合并、JSON 导入导出、校验与修复、自动备份/恢复
- 提供预编译二进制、Claude Desktop 一键扩展（.mcpb）与 Docker 容器部署

## 适用场景

- 让 AI 助手根据数据手册生成任意封装的 .PcbLib 元件
- 批量比对、重命名、合并或修复现有 Altium 元件库
- 在 CI 容器中自动生成元件库文件

## 场景标签

 · 领域:电子设计自动化/开发工具

## 证据(README 行号)

> L8: **Let an AI build your Altium libraries — it does the engineering, this tool writes the files.**
> L10: An MCP server that gives AI assistants (Claude Code, Claude Desktop, Cursor, Antigravity, VS Code Copilot — any MCP
> L11: and primitive-placement tools for Altium Designer `.PcbLib` (footprint) and `.SchLib` (symbol)

## 星数曲线

```mermaid
xychart-beta
    title "embedded-society/altium-designer-mcp 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 102 --> 117
    line [103, 104, 103, 104, 105, 106, 111, 112, 113, 115, 116, 116]
```

2026-12-04 103 → 2027-01-02 116（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `429ac0c2655c` · [字段定义](../../DATASET.md)*
