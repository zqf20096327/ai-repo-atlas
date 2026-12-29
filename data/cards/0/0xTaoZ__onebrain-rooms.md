# 0xTaoZ/onebrain-rooms

⭐ 96 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/0xTaoZ/onebrain-rooms) · [官网](https://tzheng.dev/projects/onebrain/) · 个人维护 · 中文 README

**让多个编程 Agent 在 Mac 群聊共享一份记忆的桌面应用**

macOS Apple Silicon 桌面应用（Tauri/Rust/React 构建），把本机已有的 Claude Code、Codex、Gemini CLI、DeepSeek Harness、Antigravity 等编程 Agent 汇入同一本地群聊，用户用自己的订阅而无需 API key。机制：为每个 Agent 记录读取游标实现增量提示以减少重复读取历史 token；跨厂商配额自动故障转移（vendor/模型/effort 链）；双层共享记忆（brain-recall）——git 版本化的 Markdown 热层 + 本地 SQLite FTS5 冷层证据检索，含 16 条密钥脱敏规则与历史会话一键导入；另有文件回滚、行级 diff 批注、定时任务。限制：需 Apple Silicon Mac 且至少一个已登录的编程 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 群聊协作与跨厂商配额自动故障转移
- 双层共享记忆：git 版本化 Markdown + 本地 FTS5 证据检索（brain-recall）
- 增量提示：每个 Agent 只读未见过的消息，README 报告 100 轮线程节省 80.9% 输入 token
- Agent 运行文件回滚、行级 diff 批注回传修复、密钥脱敏写入

## 适用场景

- 在同一个任务上让 Claude、Codex、Gemini 分工构建、评审、记录决策
- 一个订阅达到限额时自动切换到另一个厂商的模型继续任务
- 把多个 Agent 的会话历史导入统一团队记忆，避免重复上下文

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Claude Code, Codex, Gemini CLI, DeepSeek Harness and Antigravity work in one local Mac group chat.
> L50:  Finds Claude Code, Codex, Gemini CLI, DeepSeek Harness, Antigravity and more on your Mac. No API keys, your own su
> L54: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "0xTaoZ/onebrain-rooms 星数(近 16 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-26", "2026-12-29"]
    y-axis "stars" 33 --> 101
    line [38, 40, 41, 49, 52, 63, 87, 90, 92, 93, 94, 95, 96, 95, 96, 96]
```

2026-11-30 38 → 2026-12-29 96（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `09bf5df13ab5` · [字段定义](../../DATASET.md)*
