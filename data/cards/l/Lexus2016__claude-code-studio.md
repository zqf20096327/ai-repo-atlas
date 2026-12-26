# Lexus2016/claude-code-studio

⭐ 148 · JavaScript · 推送 2026-12-19 · [GitHub](https://github.com/Lexus2016/claude-code-studio) · [官网](https://lexus2016.github.io/claude-code-studio/) · 个人维护 · 中文 README

**Claude Code CLI 的自托管网页/桌面工作台**

为 Claude Code CLI 提供浏览器或原生窗口形式的工作区：以 SQLite 存储会话与项目设置，提供看板任务队列、定时任务与可配置 task worker、多 agent 编排、MCP 服务器与 skills 管理、SSH/Telegram 远程接入及实时输出流。前提是本机已安装并登录 Claude Code CLI（Claude Pro 或 Max 订阅）；默认仅监听 localhost，桌面版为单用户并绑定 127.0.0.1。提供 macOS/Windows/Linux 安装包，也支持 npx、npm、源码与 Docker 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网页与桌面（Electron）两种形态，共享同一本地服务器，支持旧版数据一键迁移
- Kanban 任务队列、定时任务与多 agent 编排，任务结果可先审核再采信
- 导入 Claude Code CLI 已有会话，持久化 thinking blocks 并支持界面语言翻译
- SSH 与 Telegram 远程接入，Docker 部署与容器升级数据迁移指引

## 适用场景

- 在浏览器里使用 Claude Code 并按项目组织聊天与任务
- 用看板和定时任务管理多个 Claude Code 作业
- 通过 SSH 或 Telegram 远程访问家中的 Claude Code 环境
- 导入并回看 CLI 历史会话中的推理过程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A self-hosted web and desktop workspace for Claude Code CLI: chat, Kanban tasks, and project management.**
> L66: **Prerequisites:** Node.js 18+ + Claude Code CLI installed and logged in (Claude Pro or Max subscription)

## 星数曲线

```mermaid
xychart-beta
    title "Lexus2016/claude-code-studio 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-22", "2026-12-26"]
    y-axis "stars" 143 --> 149
    line [144, 145, 146, 147, 148, 148]
```

2026-11-27 144 → 2026-12-26 148（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb7bd90bdc71` · [字段定义](../../DATASET.md)*
