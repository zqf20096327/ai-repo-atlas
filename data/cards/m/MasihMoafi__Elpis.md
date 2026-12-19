# MasihMoafi/Elpis

⭐ 54 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/MasihMoafi/Elpis) · [官网](https://elpis.masihmoafi.com/) · 个人维护

**Linux 上的 coding agent 治理套件：控制每个 agent 能看到什么**

基于 OpenAI Codex Rust 引擎分支构建的 agent harness，提供终端与桌面（Electron）两个应用，共享同一引擎与状态目录。核心机制：Context Ledger 按 token 成本逐项决定上下文准入；Smart Prune 在工具输出进入历史前压缩；Workflows 用 Kahn 算法编排多 agent 团队并按文件夹隔离写入权。仅支持 Linux x86_64，未声明支持 macOS/Windows；Smart Prune 与推理过期标记为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Context Ledger 逐项展示指令文件/文件/记忆的 token 成本并可增删
- Workflows 按 Kahn 算法分波编排多 agent，写者隔离于独立 worktree
- Smart Prune 在工具输出进入历史前确定性压缩并写审计记录
- GPT、Claude、Gemini、OpenRouter 共享同一线程状态

## 适用场景

- 运行多个 coding agent 且需要控制各自可见的上下文
- 编排多 agent 协作任务并要求每个写入经检查与复审
- 查看每次请求的 token、工具调用与缓存命中轨迹

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A coding agent should see only what you chose to show it, and a team of agents should touch only what each was give
> L61: Elpis keeps Codex's Rust engine, its tools and its sandbox, and adds its controls around the chosen model:
> L130: |Models and providers|Centers on OpenAI-compatible local use.|GPT, Claude, Gemini, and OpenRouter share one thread

## 星数曲线

```mermaid
xychart-beta
    title "MasihMoafi/Elpis 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-20 54 → 2026-12-19 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `75ad8298052d` · [字段定义](../../DATASET.md)*
