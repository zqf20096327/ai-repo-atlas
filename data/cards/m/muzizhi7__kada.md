# muzizhi7/kada

⭐ 40 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/muzizhi7/kada) · [官网](https://muzizhi7.github.io/kada/) · 个人维护 · 中文 README

**本地跨工具 Memory 中枢：让新 Agent 开场即认识你**

Kada 是一个跑在本机的 Memory 中枢，解决换 AI 编码工具时上下文丢失的问题。机制上分三块：从授权读取的本机会话、配置与仓库整理出个人画像、工程方法论与单仓 Wiki；通过 Claude Code/Codex 的原生 Hook 或 stdio MCP 把上下文自动注入 Cursor、Gemini CLI 等工具；后台按 1/6/12/24 小时周期合并去重记忆并同步，支持 undo 回滚。检索用 Okapi BM25 加一跳实体图谱，无新增变动时不调模型。扫描与索引默认关闭、本机运行，需 Node.js ≥24.7 并从源码构建 rc 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四维个人画像与四类工程方法论沉淀，开箱同步到 AGENTS.md/CLAUDE.md 等规则文件
- 跨工具上下文共享：Claude Code/Codex 走原生 Hook，Cursor/Gemini CLI 走 stdio MCP
- BM25 + 一跳实体图谱 + SKILL.md 路由的毫秒级记忆召回
- 定时自我消化：自动合并去重、替旧，支持 undo 撤销与漏跑合并

## 适用场景

- 在 Codex、Claude Code、Cursor 之间切换时自动接续同一仓库的进展
- 新开 AI 对话不用每次重讲技术栈、代码红线和项目背景
- 按仓库隔离维护工程记忆，避免全局规则文件越堆越厚、跨项目串台

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L9: 所以我做了 **Kada** —— 一个跑在自己电脑上的本地 Memory 中枢，专门解决三件事：
> L35: - **提问瞬间自动带入**：Claude Code 和 Codex 通过原生 **Hook** 在会话开始或发消息时自动注入相关上下文并留存投喂回执；Cursor、Antigravity、Gemini CLI 等工具通过本地 *
> L84: 支持 **Codex、Claude Code、Antigravity、Cursor、Gemini CLI、Qwen Code、Qoder、Pi、Copilot、OpenCode**。在控制台打开开关即可接入（Hook 自动注入 /

## 星数曲线

```mermaid
xychart-beta
    title "muzizhi7/kada 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-12-31 38 → 2027-01-02 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `98faa14985e1` · [字段定义](../../DATASET.md)*
