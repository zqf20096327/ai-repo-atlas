# magicuidesign/mcp

⭐ 236 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/magicuidesign/mcp) · [官网](https://magicui.design) · 组织维护

**Magic UI 组件的 MCP 服务器：在 AI 编辑器中检索并安装组件**

Magic UI 官方的 Model Context Protocol 服务器，将 Magic UI 组件注册表暴露给支持 MCP 的编辑器/客户端。提供两个工具：listRegistryItems 分页列出组件（支持 kind/limit/offset 与 availableKinds），getRegistryItem 返回单个组件的详情、安装命令及可选源码与示例。通过 npx CLI 一键配置或手动以 stdio 方式接入，要求 Node.js 22 以上。限制：部分客户端可用工具数量受限，kind 过滤不支持 widgets/media/devices 等大类。MIT 许可。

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

- 两个 MCP 工具：listRegistryItems 与 getRegistryItem
- 提供 8 个客户端的一键安装 CLI 参数（Antigravity/Claude Desktop/Cline/Codex/Cursor/Roo Code/VS Code/Windsurf）
- 可按 includeSource/includeExamples 拉取组件源码与示例
- 支持分页浏览注册表并查询可用的 kind

## 适用场景

- 在 AI 编辑器中用自然语言查找合适的 Magic UI 组件
- 让编辑器 Agent 直接获取组件安装命令与源码
- 浏览 Magic UI 注册表了解可用组件清单

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Official Model Context Protocol (MCP) server for Magic UI.
> L54: The server provides the following tools callable via MCP:

## 星数曲线

```mermaid
xychart-beta
    title "magicuidesign/mcp 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-24"]
    y-axis "stars" 230 --> 237
    line [231, 232, 233, 234, 235, 236, 236]
```

2026-11-25 231 → 2026-12-24 236（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `92f97c920eb5` · [字段定义](../../DATASET.md)*
