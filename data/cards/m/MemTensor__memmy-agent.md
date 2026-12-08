# MemTensor/memmy-agent

⭐ 2,382 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/MemTensor/memmy-agent) · [官网](https://memmy.bot) · 组织维护 · 中文 README

**给多个 AI agent 提供共享本地记忆与上下文的个人 agent 中枢**

Memmy Agent 将本地 AI 协作历史转化为结构化记忆，供多个 agent 共享同一份持久上下文：支持跨 agent 任务延续（Remember/Relay/Act 三层机制），接入 DeepSeek Harness、Claude Code、Codex、Cursor、OpenClaw 等 agent。提供桌面应用、memmy TUI（systemd 用户服务运行本地 Memory Service 与 Gateway）、memmy-memory 独立 CLI（localhost:18960）及 OpenAI 兼容 API（:18990）。支持 BYOK 模式使用自有模型 API，也提供注册积分的托管模式。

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

- 跨 agent 共享本地记忆：Claude Code、Codex、Cursor 等连接同一份记忆
- memmy serve 提供 OpenAI 兼容 API（:18990），memmy-memory 提供本地记忆服务（:18960）
- systemd --user 服务方式运行 Memory Service 与 Gateway，绑定 localhost
- 支持 BYOK 自有模型 API 与每月 1,000 免费积分的托管模式

## 适用场景

- 在多个编码 agent 间切换时不丢失项目上下文与偏好
- 将分散在各 AI 工具中的协作历史整合为本地结构化记忆
- 脚本与调试流程中通过 CLI 读写本地记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24:  Remember: Memmy remembers what you said and turns your local AI collaboration history into structured memory
> L34: **DeepSeek Harness, OpenClaw, Hermes, Claude Code, Codex, Cursor, WorkBuddy, OpenCode, Pi...they all work!**
> L87: memmy serve                                # Start the OpenAI-compatible API (:18990)

## 星数曲线

```mermaid
xychart-beta
    title "MemTensor/memmy-agent 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 2187 --> 2398
    line [2204, 2210, 2211, 2213, 2215, 2217, 2218, 2219, 2225, 2226, 2227, 2229, 2335, 2357, 2364, 2366, 2368, 2374, 2378, 2379, 2381, 2381]
```

2026-11-08 2,204 → 2026-12-08 2,381（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `80e65ffa332b` · [字段定义](../../DATASET.md)*
