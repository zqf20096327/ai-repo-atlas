# sanic732/P2P

⭐ 37 · MIT · 推送 2026-11-21 · [GitHub](https://github.com/sanic732/P2P) · [官网](https://sanic732.github.io/P2P/) · 个人维护

**为用户把自然语言任务改写成目标模型专用提示词的 Claude 插件**

P2P 是一个以纯文本 Markdown 组织的元提示系统，以 Claude 插件（Claude Code、Cowork、claude.ai）形式分发，另为 Gemini、GPT、Qwen 等模型提供发布附件中的文件版。用户用自然语言描述任务，通过 /p2p 命令获得按目标模型语法（XML/Markdown/JSON）编写的提示词。内部按索引、核心、知识库、Vendors、按需模块分层组织，复杂任务可召集最多八个专家角色的 QUORUM 会议；无脚本、无钩子、无网络调用。Live Specs 为可选的模型 id/价格/上下文窗口数据层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- /p2p 命令按目标模型语法生成提示词（Claude 用 XML、Gemini 用 Markdown、Grok 用 JSON）
- 分层组织：索引预加载、核心路由、知识库、按需模块（RAG/推理链/安全审计等）
- QUORUM 机制召集最多八个专家角色（Claude Code 中为真实 subagent）
- 纯 Markdown 文本，无脚本、无网络调用；40+ 菜单功能含提示词审计

## 适用场景

- 让同一份任务描述自动适配 Claude/Gemini/GPT 等不同模型的提示词写法
- 为客服机器人、技术说明等日常任务快速生成结构化提示词
- 对已有提示词做审计与优化

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A prompt that writes prompts.** Describe your task in your own words — P2P builds one precise, ready prompt for it
> L7: P2P 9 ships as a **Claude plugin** (Claude Code, Cowork, claude.ai). A file edition for other models (Gemini, GPT, Q
> L34: /p2p <model> <your task, in your own words>

## 星数曲线

```mermaid
xychart-beta
    title "sanic732/P2P 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 29 --> 38
    line [30, 31, 32, 33, 35, 36, 37, 37]
```

2026-11-29 30 → 2026-12-28 37（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `70d451e233d7` · [字段定义](../../DATASET.md)*
