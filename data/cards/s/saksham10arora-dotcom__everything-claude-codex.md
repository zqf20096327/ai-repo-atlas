# saksham10arora-dotcom/everything-claude-codex

⭐ 147 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/saksham10arora-dotcom/everything-claude-codex) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护 · 中文 README

**让 Claude Code 与 Codex 共享记忆与消息的插件套件**

一套为 Claude Code 与 Codex 安装的插件配置（21 个 skills、21 个 hooks）：两个 agent 读写同一份记忆并互见最新消息（agent-sync），附带三种检索引擎（ChromaDB 语义、LightRAG 图、CLIP 图像）、危险命令拦截 hook、会话开始健康检查（doctor，16+ 项）与经私有 GitHub 仓库的手机访问。安装方式为 Claude/Codex 插件市场一条命令或 git clone 后运行 install.sh；需要 git、Python 3.9+ 与 Claude Code，Codex 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code 与 Codex 共享记忆并互见最新消息（agent-sync）
- 21 个 hooks：危险命令拦截、测试未过不许 done、会话健康检查
- 三种检索：ChromaDB 语义、LightRAG 图、CLIP 图像搜索
- 经私有 GitHub 仓库实现手机访问，无服务器

## 适用场景

- 在两个 agent 间接力任务而不重复交代上下文
- 拦截 coding agent 发出的破坏性命令（如 rm -rf ~）
- 用手机向笔记本上的会话传递指令与语音便签
- 会话启动前自动检测工具失效并给出修复提示

## 场景标签

`Agent 记忆` `编码 Agent` `RAG` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Claude Code and Codex, working as one team.** Two agents from two different labs share one memory and see each ot
> L35: |Agents, one memory|**2**|Claude Code and Codex read the same memory and see each other's latest messages|
> L93: - **You need:** git, Python 3.9+, and Claude Code. Codex is optional (everything except agent-sync works without it

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/everything-claude-codex 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 95 --> 151
    line [99, 102, 103, 101, 103, 110, 112, 119, 118, 119, 123, 124, 128, 129, 136, 135, 136, 135, 138, 140, 147]
```

2026-11-19 99 → 2026-12-18 147（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7aaec0bbb8b4` · [字段定义](../../DATASET.md)*
