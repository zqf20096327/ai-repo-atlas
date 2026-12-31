# velloo-design/velloo

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/velloo-design/velloo) · [官网](https://velloo.design) · 组织维护

**开源设计画布，让编码 Agent 在其中做设计探索与落地**

Velloo 是一个 npm 包，包含 CLI、本地画布和 MCP 服务器。工作流程：读取应用的组件、主题与路由，在 sketchbook 中生成多个设计方向（含 mood board 与整页 mock），团队在同一画布上评论决策，选定方向后由 Agent 用应用自身组件生成真实界面与代码。本地运行、无需账号，绘图与分享链接需免费 Velloo Cloud 账户（含 300 图片额度/月）。支持 macOS/Linux/Windows，需 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI + 本地画布 + MCP 服务器三合一 npm 包
- sketchbook 生成多设计方向：mood board、整页 mock、布局
- 从应用自身组件与主题生成界面与代码，屏幕保存为可读组件树
- 8 种 Agent 插件（Claude Code/Codex/Cursor/Copilot/Gemini CLI 等）及任意 MCP 客户端接入

## 适用场景

- 让编码 Agent 在写代码前先产出多个设计方向供挑选
- 团队与客户在浏览器里对设计画布评论并回传给 Agent
- 用现有组件库（shadcn/ui、Material UI、Ant Design 等）把选定设计落成代码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L27: Velloo is one npm package: a CLI, the local canvas and an MCP server. Install it
> L66: { "mcpServers": { "velloo": { "command": "npx", "args": ["-y", "velloo", "mcp"] } } }

## 星数曲线

```mermaid
xychart-beta
    title "velloo-design/velloo 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-31"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 14, 15, 15]
```

2026-12-02 10 → 2026-12-31 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8aa0c1343dce` · [字段定义](../../DATASET.md)*
