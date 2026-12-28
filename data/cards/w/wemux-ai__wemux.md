# wemux-ai/wemux

⭐ 196 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/wemux-ai/wemux) · [官网](https://wemux.ai) · 组织维护 · 中文 README

**自托管的 AI agent 编排协作平台：人定目标，agent 在本地 worker 执行**

开源（Apache-2.0）的 agent 协作平台社区版：控制面负责规划、路由与评审，代码任务由用户自有的 worker 机器在隔离 Git worktree 中执行，每个变更回传人工评审并全程可追溯。主 agent 理解需求并调度专家 agent（Delivery Lead、前端/后端/QA 等角色），提供看板任务、实时协作会话、Drive 文件共享、IM 渠道接入（飞书/Slack/钉钉/企微等）与多节点 mesh。模型走 BYOK，密钥留在 worker 侧；托管网关、计费等为独立商业服务，不在本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- worker-first 执行：任务在隔离 worktree/分支运行，控制面不执行代码
- BYOK 模型配置，API 密钥不离开 worker 机器
- IM 入站渠道：飞书、Slack、DingTalk、WeCom、WeChat、WhatsApp
- Electron 桌面端与 React Native 移动端客户端

## 适用场景

- 团队用一个控制台管理多个 AI 编码 agent 的任务分发与评审
- 在自有机器/凭据上运行 agent，代码不出本地
- 通过飞书/Slack 等聊天工具直接向 agent 派发任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: Wemux is an open-source agent collaboration platform. It orchestrates AI agents that execute real coding work on **
> L56: - **BYOK model config** — agents run on your own model keys via OpenCode/Claude Code/Codex runtimes on the worker.
> L87: 2. **Plan** — a main agent turns your words into a structured task, picks an agent and a workspace, and routes it t

## 星数曲线

```mermaid
xychart-beta
    title "wemux-ai/wemux 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 186 --> 197
    line [187, 189, 188, 189, 190, 191, 192, 193, 194, 195, 196, 196]
```

2026-11-29 187 → 2026-12-28 196（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fb27bbbf811e` · [字段定义](../../DATASET.md)*
