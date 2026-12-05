# EvanZhang008/open-walnut

⭐ 143 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/EvanZhang008/open-walnut) · [官网](https://openwalnut.dev) · 个人维护 · 中文 README

**给开发者的自托管网页工作台：在浏览器里运行和管理 Claude Code 会话**

一个 MIT 许可的自托管 Web 应用，把 Claude Code 会话与任务、Markdown 笔记、长期记忆合并到同一网页。核心机制：CEO/lead/worker 的组织式 agent 结构，每个改动以独立会话 diff 呈现并支持行级评论回传；本地与 SSH 远程主机通过常驻 daemon 承载长跑会话，浏览器或 SSH 断开后进程继续运行，重连后从磁盘会话日志恢复历史。默认依赖已登录的 Claude Code，首次启动后台下载本地嵌入与语音模型。提供一行安装脚本、Homebrew、Mac 应用、npm 与源码五条安装途径。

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

- 会话在浏览器断开、SSH 掉线或服务器重启后持续运行，重连恢复历史
- 按会话重建 diff 并支持行级评论回传到原会话
- CEO/lead/worker 组织结构，每个项目一个 lead 管理其 Claude Code 会话
- 同一网页运行本地与 SSH 远程会话，daemon 经 SSH 自动部署

## 适用场景

- SSH 断开后继续监控远程开发机上的编码会话
- 在浏览器里并行管理多个 Claude Code 会话并逐行审查改动
- 用任务、笔记和记忆把多个项目的工作组织在一处

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L36: coding session in one web page: Claude Code, Codex, Gemini, OpenCode, and Goose, on your
> L48: - **Claude Code workspace**: Run and monitor multiple Claude Code sessions side by side
> L76: That is the whole AI setup. Every AI turn Walnut runs is a Claude Code session: Quick question (the Walnut agent), 

## 星数曲线

```mermaid
xychart-beta
    title "EvanZhang008/open-walnut 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-23", "2026-12-03", "2026-12-05"]
    y-axis "stars" 24 --> 153
    line [50, 34, 109, 132, 140, 142, 143, 143]
```

2026-11-02 50 → 2026-12-05 143（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eab9b583ace2` · [字段定义](../../DATASET.md)*
