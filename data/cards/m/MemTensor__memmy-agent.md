# MemTensor/memmy-agent

⭐ 2,422 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MemTensor/memmy-agent) · [官网](https://memmy.bot) · 组织维护 · 中文 README

**为各类 AI Agent 提供共享本地记忆与持久上下文的工具**

Memmy 将用户与各 AI 工具的本地协作历史转化为结构化记忆，供多个 Agent 共享；提供跨 Agent 的任务延续、偏好与进度传递，且自身也是可执行组织信息、继续未完成任务的 Agent。提供桌面应用、memmy TUI/CLI、memmy-memory 记忆服务 CLI 三种使用方式，Linux 下以 systemd 用户服务运行本地 Memory 与 Gateway 服务，并支持 OpenAI 兼容 API（:18990）。注册可获得每月 1,000 credits，也可切换 BYOK 使用自有模型 API。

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

- 跨 Agent 共享本地记忆与持久上下文（Claude Code、Codex、Cursor 等）
- 本地 systemd 用户服务：memmy-memory 与 memmy-gateway 绑定 localhost
- 提供 OpenAI 兼容 API（:18990）与 memmy-memory 检索/写入 CLI
- BYOK 模式可使用自有模型 API，注册赠每月 1,000 credits

## 适用场景

- 在 Claude Code、Codex 等工具间切换时延续同一份项目上下文
- 为本地多个 Agent 部署共享的记忆服务
- 通过脚本调用 memmy-memory 检索和写入记忆条目

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L28:  Remember: Memmy remembers what you said and turns your local AI collaboration history into structured memory
> L29:  Relay: switch tools without losing context—Memmy carries your project background, preferences, and progress forwar
> L72: The installer enables the local Memory Service immediately as `memmy-memory.service`. The first bare `memmy` invoca

## 星数曲线

```mermaid
xychart-beta
    title "MemTensor/memmy-agent 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2351 --> 2428
    line [2357, 2364, 2366, 2368, 2374, 2378, 2379, 2381, 2382, 2383, 2387, 2388, 2392, 2394, 2410, 2412, 2414, 2415, 2417, 2419, 2422]
```

2026-11-27 2,357 → 2026-12-26 2,422（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2830552502c2` · [字段定义](../../DATASET.md)*
