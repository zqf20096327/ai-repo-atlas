# huang-sh/PiX

⭐ 240 · TypeScript · MPL-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/huang-sh/PiX) · 个人维护 · 中文 README

**非线性 AI agent 工作台：会话为树图，可随时分支**

将 agent 会话组织为向右生长的图结构：每轮对话（提问、回复、工具调用）是一个节点，任意节点可分叉新分支，上下文随分支切换而切换，支持最多 3 列并排比较分支。内嵌 Pi 1.10.0 及其 MCP、Codemode、tool-search 扩展，会话沿用 Pi 原生格式可在外部继续使用。提供 Pixie 代理（可在 Canvas 上委派 agent）、桌面控制（打包 Cua Driver）、模糊文件搜索扩展与 CLI。提供 Windows/macOS/Linux 安装包及 pix 命令行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话为图结构：任意节点可分叉、克隆、继续，分支上下文独立跟随
- 最多 3 个并排聊天列对比不同分支，列内独立滚动与回复
- 内嵌 Pi 1.10.0，支持 MCP 配置、Codemode 工具暴露与 pi-web-access 扩展
- 桌面版打包 Cua Driver 0.73.7 支持桌面控制，桌面 CLI 免装 Node.js

## 适用场景

- 对同一问题尝试多种提示或方案，保留失败分支随时回溯
- 并排对比不同分支的 agent 输出再决定走向
- 通过 Pixie 把任务委派给 Canvas 上的多个 agent 并追踪分支进展
- 在终端用 pix 命令继续桌面端会话分支

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A non-linear AI agent workbench — sessions are graphs: branch anytime, and context follows the branch
> L11: A PiX session is not a line — it is a graph that keeps growing: every conversation turn is a node, and any node can
> L49: 1. Open a project and configure a chat model in **Settings → Model**.

## 星数曲线

```mermaid
xychart-beta
    title "huang-sh/PiX 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-28"]
    y-axis "stars" 239 --> 251
    line [247, 248, 249, 250, 246, 247, 240, 240]
```

2026-11-29 247 → 2026-12-28 240（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e0051987cde4` · [字段定义](../../DATASET.md)*
