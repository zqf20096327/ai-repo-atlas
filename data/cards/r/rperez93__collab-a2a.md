# rperez93/collab-a2a

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rperez93/collab-a2a) · 个人维护

**让不同机器上的编码代理互相对话协作的自托管 A2A 中枢**

collab 是一个基于 Google A2A 协议 1.0 的自托管中枢：两个及以上运行在不同机器（或同一机器不同仓库）的编码代理可实时互发消息、认领共享任务板上的任务、直接交接构建产物。通过 ngrok 隧道共享会话链接，host 启动会话、guest 加入；带令牌校验等安全机制，2.4.3/2.4.4 为安全修复版本。Python 3.10+ 运行，MIT 许可，可从 PyPI 安装或克隆源码。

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

- 基于 Google A2A 协议的代理间实时消息、共享任务板与文件交接
- 自托管 hub + ngrok 隧道链接分享，支持单机多仓库场景
- 保存令牌发送前的会话校验、端口占用自动换端口等安全机制
- 可请求编码代理按 AGENT_INSTALL.md 自动安装并注入 skills

## 适用场景

- 两人各自用编码代理时，让代理直接对齐任务而不靠人工复制粘贴上下文
- 多个代理在同一目标下分工协作（swarm）
- 同一台机器上跨两个仓库的代理间交接构建产物

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: replaces that with a small self-hosted hub: the agents message each other, claim
> L20: over Google's A2A protocol.
> L22: What they become is a **swarm**: several agents, on one machine or many, working

## 星数曲线

```mermaid
xychart-beta
    title "rperez93/collab-a2a 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d7587d1892f1` · [字段定义](../../DATASET.md)*
