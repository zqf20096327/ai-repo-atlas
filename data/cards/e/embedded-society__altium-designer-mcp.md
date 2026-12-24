# embedded-society/altium-designer-mcp

⭐ 113 · Rust · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/embedded-society/altium-designer-mcp) · [官网](https://github.com/embedded-society/altium-designer-mcp) · 组织维护

**让 AI 助手读写 Altium Designer 元件库的 MCP server**

面向使用 MCP 客户端（Claude Code、Claude Desktop、Cursor、VS Code Copilot 等）且需要构建/维护 Altium 元件库的工程师：提供 35 个 MCP 工具，对 .PcbLib 封装与 .SchLib 符号文件执行读取、写入、批量编辑、对比、合并、导入导出 JSON/CSV、校验修复与备份恢复；AI 负责尺寸计算与样式决策，本工具负责二进制 OLE 文件的 I/O 与原语放置，从而支持任意封装而非预置生成器。提供 Linux/macOS/Windows 预编译二进制、Claude Desktop 一键扩展、Docker 镜像与源码构建路径。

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

- 35 个 MCP 工具覆盖 .PcbLib/.SchLib 的读写、编辑、对比、合并与校验
- AI 负责工程决策（IPC-7351B、数据手册解读），工具负责文件 I/O 的分工机制
- 自动备份与恢复，挂载目录作为容器化运行的访问白名单
- 发布物带 SLSA 构建溯源证明，可用 gh attestation verify 验证

## 适用场景

- 让 AI 按数据手册自动生成 Altium 封装与符号库
- 批量重命名、更新或合并现有元件库文件
- 在 CI 中自动生成库文件到挂载目录
- 校验并修复损坏或含孤立数据的库文件

## 场景标签

 · 领域:EDA/电子设计自动化工具

## 证据(README 行号)

> L8: **Let an AI build your Altium libraries — it does the engineering, this tool writes the files.**
> L10: An MCP server that gives AI assistants (Claude Code, Claude Desktop, Cursor, Antigravity, VS Code Copilot — any MCP
> L78: The server exposes **35 tools**, working on both `.PcbLib` (footprints) and

## 星数曲线

```mermaid
xychart-beta
    title "embedded-society/altium-designer-mcp 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 96 --> 114
    line [97, 99, 101, 102, 103, 104, 103, 104, 105, 106, 111, 112, 113, 113]
```

2026-11-25 97 → 2026-12-24 113（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `66f33a30676f` · [字段定义](../../DATASET.md)*
