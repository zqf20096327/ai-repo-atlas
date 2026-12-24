# MemTensor/memmy-agent

⭐ 2,417 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MemTensor/memmy-agent) · [官网](https://memmy.bot) · 组织维护 · 中文 README

**为多个 AI Agent 提供共享本地记忆与持久上下文的中枢**

Memmy Agent 将本地 AI 协作历史转为结构化记忆，供 Claude Code、Codex、Cursor 等多个 Agent 共享，实现跨工具的任务延续与上下文携带；本身也提供可组织信息、续接未完成任务的 Agent 运行时。提供桌面应用、memmy CLI/TUI、memmy-memory CLI 三种入口，Linux 上以 systemd 用户服务（memory 与 gateway）常驻本机 localhost；支持 BYOK 模式使用自有模型 API，另有 memmy serve 提供本地 OpenAI 兼容 API（:18990）。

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

- 本地记忆服务以 systemd 用户服务常驻，绑定 localhost
- memmy-memory CLI 支持从脚本或 Agent 中检索/写入记忆
- 提供 OpenAI 兼容本地 API（:18990）与 BYOK 模式
- 支持桌面应用、CLI/TUI、源码部署多种入口

## 适用场景

- 在 Claude Code 与 Codex 等工具间切换时保留项目上下文
- 为脚本和调试工作流检索/写入本地记忆
- 只部署独立记忆服务供多个 Agent 接入

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24:  Remember: Memmy remembers what you said and turns your local AI collaboration history into structured memory
> L34: **DeepSeek Harness, OpenClaw, Hermes, Claude Code, Codex, Cursor, WorkBuddy, OpenCode, Pi...they all work!**
> L87: memmy serve                                # Start the OpenAI-compatible API (:18990)

## 星数曲线

```mermaid
xychart-beta
    title "MemTensor/memmy-agent 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2211 --> 2435
    line [2229, 2335, 2357, 2364, 2366, 2368, 2374, 2378, 2379, 2381, 2382, 2383, 2387, 2388, 2392, 2394, 2410, 2412, 2414, 2415, 2417]
```

2026-11-25 2,229 → 2026-12-24 2,417（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `85d38a0cec3f` · [字段定义](../../DATASET.md)*
