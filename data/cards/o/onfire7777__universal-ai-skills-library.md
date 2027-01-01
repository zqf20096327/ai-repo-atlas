# onfire7777/universal-ai-skills-library

⭐ 16 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/onfire7777/universal-ai-skills-library) · [官网](https://github.com/onfire7777/universal-ai-skills-library/wiki) · 个人维护

**给 Codex/Claude/Cursor 等 AI 代理的统一技能路由库**

面向本地与 CLI AI 工具的 router-first 技能系统：1,796 个技能集中于 skills/ 语料库，Go 编写的 skill-router CLI 通过生成的 manifest 做检索、确定性 preflight 路由与按需加载，避免把数千文件复制进每个客户端。为 Codex、Claude、Cursor、Gemini、Kimi、Qwen 等客户端提供紧凑适配器，并可作为 MCP server 暴露。可选 Universal AI Stack 提供本地 OpenAI 兼容路由、Kimi/OpenRouter 回退与经 llama.cpp 的本地 Qwen3-Coder 回退。通过 git clone 加安装脚本部署，MIT 许可。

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

- skill-router CLI：确定性 preflight 路由，不调用其他 LLM API
- 1,796 个技能集中存放，客户端仅加载轻量适配器
- 支持以 MCP server（stdio）方式暴露技能库
- 自动搜索 Skills.sh 并抓取公共 GitHub 技能包，含哈希校验与内容筛查

## 适用场景

- 多个 AI 编码客户端共享一套技能语料，避免逐个复制
- 长会话中按需加载对应工作流阶段的技能
- 本地 AI 栈统一管理模型回退与记忆配置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: Universal AI Skills Library is a router-first skill system for local and CLI AI
> L44: - `skill-router`, a Go CLI for search, preflight routing, validation, and skill
> L51: - compact adapters for Codex, Claude, Cursor, Gemini, OpenCode, Hermes Agent,

## 星数曲线

```mermaid
xychart-beta
    title "onfire7777/universal-ai-skills-library 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-15", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [17, 16, 16]
```

2026-12-03 17 → 2027-01-01 16（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dda521cc16d8` · [字段定义](../../DATASET.md)*
