# EvanZhang008/open-walnut

⭐ 134 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/EvanZhang008/open-walnut) · [官网](https://openwalnut.dev) · 个人维护

**自托管的网页工作台：在浏览器里组织并运行多个 Claude Code 会话**

以组织图方式管理 AI 工作流：一个 CEO agent 统管全部项目，每个项目由 lead agent 启动并管理各自的 Claude Code 会话与 worker。同一网页内提供任务、Markdown 笔记、长期记忆与代码会话视图，会话在浏览器断开、SSH 掉线或服务重启后继续运行；每个会话的改动生成独立 diff，可逐行评论并回传到同一会话。支持本地与 SSH 远程主机上的会话，通过各主机上的 daemon 维护长驻进程。自托管、本地优先、无遥测，数据存于 ~/.open-walnut/。运行依赖已安装并登录的 Claude Code。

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

- CEO/lead/worker 组织图结构，每个项目独立管理 Claude Code 会话
- 会话跨浏览器断开、SSH 掉线、服务器重启持续运行（无需 tmux）
- 基于会话自身历史重建每会话 diff，支持逐行评论回传
- 本地关键词与向量索引检索笔记与记忆，内置 Qwen3-Embedding-0.6B 与 Qwen3-ASR 本地模型

## 适用场景

- 在网页里同时监控多个本地与远程开发机上的编码会话
- SSH 断开后回到页面继续查看会话输出与历史
- 把任务、笔记、记忆与 AI 会话放在同一视图管理
- 按会话审查代码改动并在线提交评审意见

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L23: Walnut runs its agents on Claude Code, signed in once.
> L36: coding session in one web page: Claude Code, Codex, Gemini, OpenCode, and Goose, on your
> L48: - **Claude Code workspace**: Run and monitor multiple Claude Code sessions side by side

## 星数曲线

```mermaid
xychart-beta
    title "EvanZhang008/open-walnut 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 131 --> 145
    line [142, 143, 144, 137, 138, 139, 132, 133, 134, 134]
```

2026-11-30 142 → 2026-12-29 134（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fd4ed98d0f1b` · [字段定义](../../DATASET.md)*
