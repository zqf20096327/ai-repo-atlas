# Mukicheung/SymHost

⭐ 359 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Mukicheung/SymHost) · 个人维护 · 中文 README

**个人 AI 系统：多机总控、三栏工作台与本地记忆库**

由四个模块组成的本地优先个人 AI 计算系统：ai-town 提供跨多机/NAS 的硬件与服务遥测总控、会话流转网关及原生 iOS 26 Liquid Glass 客户端；agy-suite 提供三栏并发 agent 工作台与移动 PWA；palimpsest 基于 SQLite FTS5 实现跨 Claude Code、Codex CLI、Antigravity 的本地会话记忆检索；另有本地 token 用量统计工具。零 pip/npm 运行时依赖，数据全部留在本地磁盘。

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

- 三栏并发工作台：工作区、任务流与 20+ 并发 subagent 同屏呈现
- SQLite FTS5 + CJK Bigram 本地记忆引擎，跨工具 sub-10ms 检索
- 多机/NAS 硬件端口遥测总控与 iOS 26 原生客户端
- 零 pip/npm 运行时依赖，会话与索引 100% 本地

## 适用场景

- 在桌面浏览器和 iPhone 之间同步接管 AI agent 会话
- 让新会话召回跨 Claude Code/Codex/Antigravity 的历史工程决策
- 统计本地多 agent 的 token 用量与开销

## 场景标签

`Agent 记忆` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A local-first personal AI compute system synced across every screen — live agent session handoff across a 3-pane w
> L54: - **Noise-Stripped SQLite FTS5 + CJK Bigram Engine**: Single-file Python stdlib engine (`palimpsest/chat-recall/rec

## 星数曲线

```mermaid
xychart-beta
    title "Mukicheung/SymHost 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 376
    line [9, 83, 160, 196, 233, 267, 314, 330, 343, 343]
```

2026-12-23 9 → 2027-01-02 343（+334）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9427d24bcab2` · [字段定义](../../DATASET.md)*
