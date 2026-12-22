# magicuidesign/mcp

⭐ 236 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/magicuidesign/mcp) · [官网](https://magicui.design) · 组织维护

**Magic UI 组件库的 MCP 服务器，供 AI 编辑器检索安装组件**

Magic UI 官方的 Model Context Protocol 服务器，将 Magic UI 组件注册表接入 AI 编辑器/客户端。提供两个 MCP 工具：listRegistryItems 分页列出组件名称与描述，getRegistryItem 返回单个组件的安装指令、可选源码与示例。需 Node.js 22+，通过 npx 命令为 cursor/windsurf/claude/cline/roo-cline 等客户端自动写入 MCP 配置，或手动添加 JSON 配置。服务器直接读取在线注册表而非硬编码分类，且未将 widgets/media 等宽泛语义建模为一级类别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 listRegistryItems 与 getRegistryItem 两个 MCP 工具
- 支持分页浏览组件注册表（limit/offset/availableKinds）
- npx 命令一键写入五种客户端的 MCP 配置
- 直接读取在线 Magic UI 注册表

## 适用场景

- 在 Cursor 等编辑器中对话式检索 Magic UI 组件
- 让 AI 客户端获取组件安装指令与源码
- 按组件类型分页浏览组件库

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Official ModelContextProtocol (MCP) server for Magic UI.
> L48: The server provides the following tools callable via MCP:

## 星数曲线

```mermaid
xychart-beta
    title "magicuidesign/mcp 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-22"]
    y-axis "stars" 230 --> 237
    line [232, 231, 232, 233, 234, 235, 236, 236]
```

2026-11-23 232 → 2026-12-22 236（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3c2b1b7171d7` · [字段定义](../../DATASET.md)*
