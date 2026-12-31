# embedded-society/altium-designer-mcp

⭐ 116 · Rust · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/embedded-society/altium-designer-mcp) · [官网](https://github.com/embedded-society/altium-designer-mcp) · 组织维护

**让 AI 助手读写 Altium 元件库的 MCP 服务器**

面向构建和维护 Altium Designer 元件库的工程师：提供 35 个 MCP 工具，供 Claude Code、Cursor 等 MCP 客户端读写 .PcbLib/.SchLib 二进制文件（OLE 复合格式），完成封装与原理图符号的创建、编辑、比较、合并、校验、修复与备份恢复。分工机制为 AI 负责工程决策（IPC-7351B 计算、数据手册解读），本工具负责文件 I/O 与图元放置，因此不限于预编程封装类型。提供 Linux/macOS/Windows 预编译二进制、Claude Desktop 一键扩展、Docker 镜像与源码构建。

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

- 35 个 MCP 工具覆盖 .PcbLib/.SchLib 的读写、编辑、比较、合并、校验与备份
- AI 负责工程推理、工具负责文件 I/O 的分工架构
- 支持自动备份与还原、SLSA 构建来源证明
- 支持 STEP 3D 模型提取与 JSON/CSV 导入导出

## 适用场景

- 让 AI 按数据手册自动生成 Altium 封装和符号库
- 批量重命名、更新或合并现有元件库
- 用正则/glob 搜索和比对多个库文件内容

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: An MCP server that gives AI assistants (Claude Code, Claude Desktop, Cursor, Antigravity, VS Code Copilot — any MCP
> L38: |Reading/writing Altium files|This tool|
> L59: > **Client Setup** — verified configuration for Claude Code, Claude

## 星数曲线

```mermaid
xychart-beta
    title "embedded-society/altium-designer-mcp 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 100 --> 117
    line [101, 102, 103, 104, 103, 104, 105, 106, 111, 112, 113, 115, 116, 116]
```

2026-12-02 101 → 2026-12-31 116（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `37781713935e` · [字段定义](../../DATASET.md)*
