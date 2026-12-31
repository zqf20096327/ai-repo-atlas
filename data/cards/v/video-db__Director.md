# video-db/Director

⭐ 1,623 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/video-db/Director) · [官网](https://chat.videodb.io) · 组织维护

**构建视频 AI Agent 的框架：搜索、剪辑、生成等视频工作流**

Director 是一个用于构建视频 Agent 的框架，底层基于 VideoDB 的视频基础设施。它提供推理引擎负责工作流编排与决策，配合聊天式 UI、视频播放器和媒体库视图，内置 20 多个可定制的视频 Agent，覆盖摘要、搜索、剪辑、配音、字幕、文本生成影片等任务，并支持接入 LLM 与 GenAI API。安装方式为 git clone 后运行 setup.sh，需 Python 3.9+、Node.js 22.8.0+，支持 Mac/Linux/Windows(WSL)。也可通过 MCP 在 Claude/ChatGPT 等客户端中操作 VideoDB 账户中的视频。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 20+ 可定制的预构建视频 Agent（摘要、搜索、剪辑、配音、字幕等）
- 推理引擎负责上下文理解、多 Agent 编排与实时进度反馈
- 提供 chat 式 UI、视频播放器与集合视图的完整架构
- 支持通过远程 MCP 服务器在 Claude/ChatGPT/Cursor 等客户端中访问同一视频库

## 适用场景

- 用自然语言让 Agent 完成视频搜索、剪辑、摘要并分享到 Slack
- 从脚本一键生成带配音的完整影片
- 对媒体库做索引、整理与多语言字幕翻译
- 在自己的云端或本地部署并扩展自定义 Agent

## 场景标签

`Agent 框架` `多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Framework to build video agents that can reason through complex video tasks like search, editing, compilation, gen
> L93: - **Backend Reasoning Engine:** Handles workflows and decision-making. Checkout the backend folder in director code
> L126: - Python 3.9 or higher

## 星数曲线

```mermaid
xychart-beta
    title "video-db/Director 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1590 --> 1626
    line [1593, 1597, 1600, 1602, 1604, 1605, 1606, 1607, 1608, 1609, 1608, 1611, 1613, 1614, 1616, 1617, 1620, 1621, 1623, 1623]
```

2026-12-02 1,593 → 2026-12-31 1,623（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b9e204091eb5` · [字段定义](../../DATASET.md)*
