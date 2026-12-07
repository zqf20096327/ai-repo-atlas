# EvanZhang008/open-walnut

⭐ 143 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/EvanZhang008/open-walnut) · [官网](https://openwalnut.dev) · 个人维护 · 中文 README

**为开发者提供单网页管理本地与远程 Claude Code 会话**

自托管、本地优先的 Web 应用，将 Claude Code 会话组织为 CEO/lead/worker 的组织结构，每个项目由 lead 运行会话。会话在 SSH 断开或浏览器关闭后持续运行（依赖每主机的常驻 daemon），每个会话有独立 diff 审查、行内评论、任务/项目层级、Markdown 笔记与长期记忆，支持本地向量与关键词检索（Qwen3-Embedding-0.6B 与 Qwen3-ASR 本地模型）。提供一行安装脚本、Homebrew、Mac 应用与 npm 包，也可从源码检出运行，MIT 许可、无遥测。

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

- CEO/lead/worker 组织结构，每个项目独立运行 Claude Code 会话
- 会话跨浏览器断开、SSH 掉线与服务器重启持续运行
- 按会话独立 diff 审查，可加行内评论并回传同一会话
- 本地嵌入与语音模型（Qwen3-Embedding-0.6B / Qwen3-ASR）支持笔记检索

## 适用场景

- 在浏览器中同时监控本地与远程开发机上的多个 Claude Code 会话
- SSH 掉线后无需 tmux 继续保持编码会话运行
- 以任务、笔记与记忆为中心组织 AI 编码工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L36: coding session in one web page: Claude Code, Codex, Gemini, OpenCode, and Goose, on your
> L48: - **Claude Code workspace**: Run and monitor multiple Claude Code sessions side by side
> L52: - **Durable sessions**: Sessions keep running across browser disconnects, dropped SSH

## 星数曲线

```mermaid
xychart-beta
    title "EvanZhang008/open-walnut 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-23", "2026-12-03", "2026-12-07"]
    y-axis "stars" 24 --> 153
    line [34, 109, 132, 140, 142, 143, 143]
```

2026-11-07 34 → 2026-12-07 143（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8c93902ef4de` · [字段定义](../../DATASET.md)*
