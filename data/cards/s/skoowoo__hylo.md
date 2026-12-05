# skoowoo/hylo

⭐ 112 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/skoowoo/hylo) · [官网](https://skoo.build/apps/hylo) · 个人维护 · 中文 README

**内置个人 AI 的本地笔记应用：把笔记编译成 AI 可用上下文**

Hylo 是一款笔记应用，内置个人 AI：用户用 WYSIWYG Markdown 编辑器与浏览器剪藏扩展写笔记，AI 将笔记编译为结构化上下文（/_knowledge/ 知识 wiki 与 /_memory/ 个人记忆），并以 Markdown 文件形式存放在用户自己的 vault 中。AI 机器人可在笔记到达或按计划触发自动执行编译、更新记忆等任务，支持通过 WeChat、Discord、Telegram 对话。架构为一个自包含 Go 二进制（内置 SQLite 与全文索引），数据留在本机；需先安装至少一个受支持的 agent CLI（如 Pi）。提供 macOS 桌面安装包与远程部署脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笔记编译为结构化上下文：/_knowledge/ 知识 wiki 与 /_memory/ 个人记忆
- 上下文以 Markdown 存于用户自己的 vault，可共享 Obsidian vault
- 机器人按笔记到达或计划自动触发，可接入 WeChat/Discord/Telegram
- 可切换底层 agent CLI：Claude Code、Codex、OpenCode、Cursor Agent、GitHub Copilot CLI、Pi

## 适用场景

- 在本地管理笔记并让 AI 基于个人上下文回答与执行任务
- 剪藏网页自动编译进个人知识 wiki
- 通过微信/Telegram 与自己的个人 AI 对话

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Hylo is a notes app with a Personal AI built in. You write; AI compiles your notes into context about you; your own 
> L33: - **Not tied to a vendor.** Hylo drives the agent CLI you choose (**Claude Code, Codex, OpenCode, Cursor Agent, Git

## 星数曲线

```mermaid
xychart-beta
    title "skoowoo/hylo 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 99 --> 113
    line [101, 100, 101, 104, 105, 106, 107, 108, 109, 111, 112, 112]
```

2026-11-02 101 → 2026-12-05 112（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `ce32f4ec317d` · [字段定义](../../DATASET.md)*
