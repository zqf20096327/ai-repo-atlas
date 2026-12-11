# aicanvas-me/aicanvas

⭐ 80 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/aicanvas-me/aicanvas) · [官网](https://aicanvas.me) · 组织维护

**为 AI agent 提供的 React 设计系统与 78 个 MIT 组件库**

面向 Claude、Codex、Cursor 等 AI 编码工具的 React 设计系统：包含 78 个 MIT 许可的成品组件（卡片、玻璃拟态、背景、3D 等类别）、免费的 Andromeda Legacy 设计系统（39 组件、4 模板）与 820 个 Line 图标。组件以真实源码复制进用户项目而非作为依赖安装，通过 shadcn CLI 一条命令完成，每个免费组件附一条 remix prompt。同时提供 MCP server 与 /llms.txt 等纯文本入口供 agent 自动检索、读取与安装；Premium 部分单独付费且不开源。依赖 Tailwind CSS v4、React 19 与 Framer Motion。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 组件以真实源码安装进项目，非依赖包
- 提供 MCP server 与 llms.txt 供 AI agent 自主搜索、读取、安装
- 免费 Andromeda Legacy 设计系统含 tokens、组件与 agent 读取的规则文件 rules.md
- 每个免费组件附一条平台无关的 remix prompt

## 适用场景

- 让 AI agent 在项目里按设计系统规则生成整页界面
- 用一条 shadcn 命令把成品组件源码装进 React 项目
- 为 AI 编辑器配置 MCP server 自动取用组件目录

## 场景标签

 · 领域:前端开发/组件库

## 证据(README 行号)

> L8:  A complete React design system for Claude, Codex, Cursor or any AI agent, plus
> L132: A design system is tokens, components and the rules that hold them together, so
> L161: claude mcp add aicanvas -- npx -y @aicanvas/mcp

## 星数曲线

```mermaid
xychart-beta
    title "aicanvas-me/aicanvas 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 68 --> 81
    line [69, 70, 72, 74, 75, 76, 77, 78, 80, 80]
```

2026-11-12 69 → 2026-12-11 80（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `264127de48e2` · [字段定义](../../DATASET.md)*
