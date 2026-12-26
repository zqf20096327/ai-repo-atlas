# 398894496-arch/KRouter

⭐ 81 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/398894496-arch/KRouter) · [官网](https://398894496-arch.github.io/KRouter/) · 个人维护 · 中文 README

**为 Claude Code/Codex/Cursor 等编码 agent 提供本地 Markdown 记忆与 MCP 服务**

以纯 Markdown 文件夹为存储的本地记忆层：写入路径零 LLM 调用，检索基于 SQLite FTS5 与笔记自身的链接图，不依赖独立图数据库。每个回答标注来源页面，无相关内容时明确拒答；每晚蒸馏生成 provisional 页面可审查或 git revert，被推翻的规则标记为 dead 避免过期答案。通过 MCP/plugin/hook 接入各编码工具，可选 Gemini API key 启用 Decision Gate，完全离线可用。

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

- 零 LLM 写入路径，夜间蒸馏产出可审查、可 git revert 的规则页
- 检索走 vault 自身链接图与 SQLite FTS5，无需额外图数据库
- 可选 Gemini Decision Gate（0 输出 token），无 key 时静默回退本地词法门
- 记忆为普通 Markdown 文件夹，可用 Obsidian 打开，krouter view/why 可查看与解释

## 适用场景

- 让 Claude Code/Cursor 记住此前定下的规则与决策
- 在完全离线环境为编码 agent 提供长期记忆
- 把 Markdown 笔记库同时作为可引用的知识库
- 团队自托管多份独立记忆（实验性）

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5: Local, plain-Markdown memory for Claude Code, Codex, Cursor and any MCP app. Every answer names the page it came fro
> L83: - **Each message (two modes):** the prompt hook looks the message up locally over SQLite FTS5 + the vault's own lin
> L109: |App|How it connects|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `29f588c5c1e9` · [字段定义](../../DATASET.md)*
