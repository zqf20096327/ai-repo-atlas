# mishafyi/OpenDesign-MCP

⭐ 5 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mishafyi/OpenDesign-MCP) · [官网](https://www.npmjs.com/package/@mishafyi/opendesign-mcp) · 个人维护

**为 AI agent 提供跨三个 UI 组件源搜索的 MCP server**

一个 MCP server，核心工具 `search_components` 搜索随包内置的 181,442 条组件索引，覆盖全部发布索引的 shadcn 合作伙伴 registry、21st.dev 市场与 UIverse.io 元素，并返回各条目的安装方式（npx shadcn 命令或页面复制路径）。索引为纯 TSV 随 npm 包分发，搜索不发起网络请求；支持按来源、类型过滤与按书签/收藏排序。面向在 Claude Code、Cursor、VS Code、Zed 等 MCP 客户端中使用 agent 构建 UI 的开发者。需 Node.js 24 及以上。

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

- 单一搜索覆盖 shadcn 合作伙伴 registry、21st.dev 与 UIverse 三个来源
- 索引 181,442 条组件随包内置，搜索离线执行、无网络请求
- 每条结果给出安装方式（npx shadcn add 命令或复制页面）
- 索引为纯 TSV，可 grep，服务器指令标注数据文件夹位置

## 适用场景

- 让 agent 在写 UI 前先搜索并安装现成组件
- 按关键词查找可安装的 shadcn block 或 21st.dev 组件
- 在 UIverse 中查找可复制的 CSS/Tailwind 元素

## 场景标签

 · 领域:开发者工具/前端

## 证据(README 行号)

> L23: An MCP server that finds a UI component to install before your agent writes one. Its tool, `search_components`,
> L63: - 📴 **Offline**: the index ships with the package, so a search makes no network request

## 星数曲线

```mermaid
xychart-beta
    title "mishafyi/OpenDesign-MCP 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-02 3 → 2026-12-21 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `77313fbc638a` · [字段定义](../../DATASET.md)*
