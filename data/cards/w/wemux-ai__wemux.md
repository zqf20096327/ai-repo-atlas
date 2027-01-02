# wemux-ai/wemux

⭐ 197 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/wemux-ai/wemux) · [官网](https://wemux.ai) · 组织维护 · 中文 README

**自托管 AI agent 协作平台：人在回路的多智能体编码交付**

开源（Apache-2.0）的 agent 编排与交付控制台：人类设定目标，AI agent 在用户自有机器的隔离 Git worktree 中执行编码任务，控制平面负责规划、路由与审查，每次变更以 diff 形式回到人工审核。支持 kanban 任务管理、专家 agent 角色配置、飞书/Slack 等入站渠道、多节点 worker mesh、BYOK 模型配置（模型密钥留在 worker 侧），提供 Electron 桌面与移动端客户端。托管网关、计费等能力为独立商业服务，不含在本仓库内。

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

- worker-first 执行：代码在隔离 worktree 中由 worker 守护进程运行，控制平面不执行代码
- BYOK 模型配置：通过 OpenCode/Claude Code/Codex 运行时使用自有模型密钥
- 多节点 mesh：连接多个 worker，按能力路由，支持 easytier 分组
- 飞书/Slack/DingTalk/企业微信/WeChat/WhatsApp 入站渠道集成

## 适用场景

- 团队让多个 agent 在自有机器上并行执行编码任务
- 编码 agent 的产出经人工审核后再合并
- 通过 IM 渠道用自然语言下发任务给 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: Wemux is an open-source agent collaboration platform. It orchestrates AI agents that execute real coding work on **
> L56: - **BYOK model config** — agents run on your own model keys via OpenCode/Claude Code/Codex runtimes on the worker.
> L88: 3. **Execute** — the worker prepares an isolated Git worktree on your machine, and the agent runtime (OpenCode / Cl

## 星数曲线

```mermaid
xychart-beta
    title "wemux-ai/wemux 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 187 --> 198
    line [188, 189, 190, 191, 192, 193, 194, 195, 196, 197, 197]
```

2026-12-04 188 → 2027-01-02 197（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d34281e35603` · [字段定义](../../DATASET.md)*
