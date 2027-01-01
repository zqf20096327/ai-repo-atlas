# magicuidesign/mcp

⭐ 238 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/magicuidesign/mcp) · [官网](https://magicui.design) · 组织维护

**给 AI 编辑器提供 Magic UI 组件检索与安装命令的 MCP 服务器**

官方 Magic UI MCP 服务器，供编程 agent 从组件注册表查找 React 组件并获取安装命令、源码、CSS 与示例。提供只读工具：searchComponents 按关键词排序组件（本地缓存注册表，不外发搜索词），listRegistryItems 列出全部条目，getRegistryItem 获取安装命令与依赖，支持包含源码、示例与相关条目的选项。要求 Node.js 22 以上，通过 npx 以 stdio 方式接入多种客户端。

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

- searchComponents 基于本地缓存的注册表排序，不外发搜索词
- getRegistryItem 返回安装命令、源码、css/cssVars 与示例
- 通过 mcpServers 配置以 stdio 方式接入多款客户端

## 适用场景

- 在 AI 编辑器里用自然语言描述需求找到对应 Magic UI 组件
- 让编程 agent 直接读取组件源码与示例代码
- 获取组件的安装命令与依赖清单

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: The official Magic UI MCP server lets your coding agent find React components and get install commands, source code,
> L30: Configure your client to run `npx -y @magicuidesign/mcp@latest` over stdio.

## 星数曲线

```mermaid
xychart-beta
    title "magicuidesign/mcp 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-27", "2027-01-01"]
    y-axis "stars" 232 --> 239
    line [233, 234, 235, 236, 238, 238]
```

2026-12-03 233 → 2027-01-01 238（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e60b253bd11a` · [字段定义](../../DATASET.md)*
