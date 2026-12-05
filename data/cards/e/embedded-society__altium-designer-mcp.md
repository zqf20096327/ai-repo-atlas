# embedded-society/altium-designer-mcp

⭐ 103 · Rust · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/embedded-society/altium-designer-mcp) · [官网](https://github.com/embedded-society/altium-designer-mcp) · 组织维护

**让 MCP AI 助手读写 Altium 元件库的文件工具服务器**

面向构建和维护 Altium Designer 元件库、使用 MCP 客户端的工程师：AI 负责 IPC-7351B 计算、封装布局与数据手册解读，本工具负责读写 .PcbLib/.SchLib 二进制文件与图元放置。暴露 35 个 MCP 工具，覆盖库读取、写入、对比、原地编辑、组件管理、合并/导出/校验/修复、STEP 模型提取及自动备份恢复。提供三平台预编译二进制、Claude Desktop 扩展、Docker 镜像与源码构建；Linux 二进制需 glibc 2.34+，发布物带 SLSA 构建来源证明。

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

- 35 个 MCP 工具，操作 .PcbLib 封装与 .SchLib 符号两类库
- AI 与工具分工：AI 做工程决策，工具做文件 I/O 与图元放置
- 库级操作：diff、合并、JSON/CSV 导出导入、校验、修复
- 自动备份/恢复与挂载目录白名单访问控制

## 适用场景

- 让 AI 按数据手册生成任意封装而非仅预置封装类型
- 批量重命名、跨库复制、合并多个元件库
- 对现有库做校验、修复与差异对比
- 在容器/CI 中批量生成库文件到挂载目录

## 场景标签

 · 领域:电子设计自动化/工具

## 证据(README 行号)

> L8: **Let an AI build your Altium libraries — it does the engineering, this tool writes the files.**
> L10: An MCP server that gives AI assistants (Claude Code, Claude Desktop, Cursor, Antigravity, VS Code Copilot — any MCP
> L47: Anyone who **builds or maintains Altium component libraries** and uses an **MCP-capable AI
> L78: The server exposes **35 tools**, working on both `.PcbLib` (footprints) and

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ebd21dc84f66` · [字段定义](../../DATASET.md)*
