# magicuidesign/mcp

⭐ 238 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/magicuidesign/mcp) · [官网](https://magicui.design) · 组织维护

**面向 AI 编辑器的 Magic UI 组件检索 MCP 服务器**

官方 Magic UI MCP 服务器：让编码 agent 从 Magic UI 注册表查找 React 组件，并获取安装命令、源代码、CSS 与示例。提供两个只读工具 listRegistryItems（分页列出组件名与描述）与 getRegistryItem（按名称返回安装命令、注册表 URL、依赖，可选返回源码/CSS 变量/示例/关联项）。要求 Node.js 22 以上，通过 npx 以 stdio 方式接入各客户端，MIT 许可。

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

- 两个只读工具：组件清单检索与按名称获取详情
- 可返回组件源代码、CSS、CSS 变量与最多两条示例
- 官方支持 8 个客户端（Cursor/Claude Desktop/VS Code 等）
- 手动配置方式：npx -y @magicuidesign/mcp@latest 走 stdio

## 适用场景

- 在 AI 编辑器中用自然语言查找 Magic UI 组件并直接获取安装命令
- 让编码 agent 读取组件源码与 CSS 后按需修改
- 分页浏览注册表中的全部组件及关联依赖

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: The official Magic UI MCP server lets your coding agent find React components and get install commands, source code,
> L30: Configure your client to run `npx -y @magicuidesign/mcp@latest` over stdio.

## 星数曲线

```mermaid
xychart-beta
    title "magicuidesign/mcp 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-27", "2026-12-31"]
    y-axis "stars" 231 --> 239
    line [232, 233, 234, 235, 236, 238, 238]
```

2026-12-02 232 → 2026-12-31 238（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0dd9660c362b` · [字段定义](../../DATASET.md)*
