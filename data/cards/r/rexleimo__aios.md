# rexleimo/aios

⭐ 64 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rexleimo/aios) · [官网](https://cli.rexai.top/) · 个人维护 · 中文 README

**给 AI 编码 agent 加跨会话记忆与多 agent 协调的本地控制层**

AIOS 是本地运行的 agent 控制平面，构建在用户已有的编码 CLI（Codex CLI、Claude Code、Gemini CLI、OpenCode 等）之上，不替换 agent 本身。核心机制包括：ContextDB 跨会话项目记忆、自适应工作流路由、多 agent 并行分工、带检查点的可恢复长任务、以及以证据信封（命令、退出码、哈希、测试输出）记录每次运行。数据全部留在本机。安装提供 macOS/Linux 与 Windows 脚本，源码方式需额外构建 rex-harness 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ContextDB 本地跨会话项目记忆，aios memo search 可检索
- 多 agent 并行分工与带检查点的可恢复长任务
- 每次运行生成证据信封（命令、退出码、哈希、测试输出）
- 插件系统支持 GitHub 安装及 wasm/Node/LiteBox 运行时

## 适用场景

- 大型重构等跨多天会话的长任务延续
- 夜间无人值守运行发布交接并在中断后恢复
- 把一个任务拆给多个并行 agent 协作完成
- 本地审计 agent 每次改动的可验证证据

## 场景标签

`Agent 记忆` `多智能体` `浏览器自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **The local-first control plane for long-horizon coding agents.**
> L18: **It runs on top of the agent you already use** — Codex CLI, Claude Code, Gemini CLI, OpenCode, Hermes, Grok, WorkB

## 星数曲线

```mermaid
xychart-beta
    title "rexleimo/aios 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-16", "2026-12-25"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-26 62 → 2026-12-25 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f164eee44ebd` · [字段定义](../../DATASET.md)*
