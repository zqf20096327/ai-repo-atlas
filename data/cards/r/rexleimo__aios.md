# rexleimo/aios

⭐ 62 · JavaScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/rexleimo/aios) · [官网](https://cli.rexai.top/) · 个人维护 · 中文 README

**为编码 agent 提供跨会话记忆、多 agent 协作与证据校验的本地控制平面**

运行在既有编码客户端（Codex CLI、Claude Code、Gemini CLI 等）之上的本地控制层，不替换 agent 本体。提供 ContextDB 跨会话项目记忆（拉取式、存于 .aios/）、工作流策略路由、多 agent 并行团队、可断点续跑的通宵任务，以及以证据信封（命令、退出码、哈希、测试输出）记录的可验证产出。通过脚本安装，aios init 检测并接入已装客户端， Rex 为默认工作流。要求 Node.js 24 LTS、Git 与至少一个受支持的编码客户端。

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

- ContextDB 拉取式跨会话项目记忆，数据全部留在本地
- 多 agent 团队并行分工与可断点续跑的通宵任务
- 每次运行生成证据信封（命令、退出码、哈希、测试输出）
- 接入 codex/claude/gemini/opencode/hermes/grok 等 10 种编码客户端

## 适用场景

- 大型重构等跨多天任务中保留历史决策与上下文
- 让 agent 通宵完成发布交接并在中断后恢复
- PR 审查等多步骤工作拆分给并行 agent 并收集验证证据
- 压缩 agent 输出以节省 token（RTK/Caveman/Headroom）

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **The local-first control plane for long-horizon coding agents.**
> L18: **It runs on top of the agent you already use** — Codex CLI, Claude Code, Gemini CLI, OpenCode, Hermes, Grok, WorkB
> L123: `rex-harness` is a required planning runtime for AIOS. Release installers already bundle the pinned submodule, so 

## 星数曲线

```mermaid
xychart-beta
    title "rexleimo/aios 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 60 --> 63
    line [61, 62, 61, 62, 62]
```

2026-10-27 61 → 2026-11-29 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `94b7f678cff9` · [字段定义](../../DATASET.md)*
