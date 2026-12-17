# mirabase/mirabase

⭐ 472 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护 · 中文 README

**给 AI agent 提供统一文件、知识与记忆的开源上下文引擎**

面向 agent 网络的开源上下文引擎，将版本化文件系统、知识库与长期记忆建立在同一数据层上：每次改动皆为可 diff/回滚的版本，记忆条目引用来源版本与句子，文件变更后在连接语言模型的前提下后台更新。Context Compiler 按令牌预算返回带来源的片段与记忆，README 称 LoCoMo 测试中输入令牌降 82%、保持 96% 准确率。通过 MCP、REST API、多语言 SDK 与 CLI 接入；支持 Docker 自托管或 Mirabase Cloud 托管服务。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件、知识库与长期记忆绑定同一版本化数据层
- 记忆引用来源版本与句子，随文件变更后台更新
- Context Compiler 在令牌预算内返回带来源的片段与记忆
- 多语言 SDK（TypeScript/Python/Go）与 MCP 服务器接入

## 适用场景

- 让多个 coding agent（Claude Code/Codex 等）共享同一份文件与记忆
- agent 交接任务时延续上下文，避免各持不同事实
- 文件改动后自动更新由此衍生的记忆条目
- 在令牌预算内检索带引用的上下文片段

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is everything you need to give your agents better context: one open-source engine for versioned files, a 
> L91: **The problem: split systems and drifting context.** Files, search indexes, memory stores, and each agent's notes a
> L96: - **Context Compiler.** One call returns the passages and memories a task needs, with their sources, within a token

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 55 --> 334
    line [78, 91, 113, 149, 189, 243, 311]
```

2026-12-10 78 → 2026-12-17 311（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cfd51d7af016` · [字段定义](../../DATASET.md)*
