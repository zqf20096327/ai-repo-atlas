# freehul/sgme

⭐ 20 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/freehul/sgme) · 个人维护 · 中文 README

**给 AI 助手提供跨会话、多智能体共享的长期记忆引擎**

SGME 以记忆中枢形式接管三项数据：对话沉淀的结构化记忆、自建技能库（git 管理+索引）、共享 WIKI 知识库。工作流分捕获（L0 原始层 Markdown 落盘）、蒸馏（去重/合并/矛盾检测，14 维标签）、注入（按场景检索后注入对话开头）三步，检索为 BM25+向量+标签混合方式，支持记忆溯源、标记纠正、自动过期与每日备份。通过 HTTP+MCP 双协议接入，提供 DSH（DeepSeek Harness）与 WorkBuddy 插件适配器；单机运行，Python+SQLite，无 GPU 与外部数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆/技能/WIKI 三模块接管，跨会话与多智能体共享
- 场景化注入：按聊天/编码/工作模式只注入相关记忆
- 混合检索（BM25+向量+标签）与记忆溯源、冲突消解
- HTTP+MCP 双协议接入，内置 DSH 与 WorkBuddy 适配器

## 适用场景

- 让 AI 助手在新会话中记住我的偏好与项目背景
- 多个 AI agent 共享同一份记忆与知识库
- 把自建提示词/工作流/模板集中管理并跨设备同步
- 中文对话的记忆蒸馏与检索

## 场景标签

`Agent 记忆` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Switch AIs, keep everything. SGME takes over your memory, skills, and wiki knowledge base — memory is shared across 
> L113: - **Multi-protocol access**: HTTP + MCP dual entry; built-in adapters for mainstream agents, one-click integration
> L159: ## Install as a DSH plugin (DeepSeek Harness)

## 星数曲线

```mermaid
xychart-beta
    title "freehul/sgme 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-11-29", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-20"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 20, 20]
```

2026-11-21 17 → 2026-12-20 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ac7597bb5640` · [字段定义](../../DATASET.md)*
