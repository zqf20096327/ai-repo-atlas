# hansipie/ecotokens

⭐ 27 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hansipie/ecotokens) · 个人维护

**为 Claude Code 等 AI 编码代理压缩工具输出、节省上下文 token 的 Rust CLI**

ecotokens 通过 PreToolUse/PostToolUse 钩子拦截 shell 命令与 Read/Grep/Glob 等原生工具结果，按命令族过滤压缩后返回给模型，并在本地记录节省的 token 数。支持 Claude Code、Codex、Gemini CLI、Qwen Code、OpenCode 等多个代理，一条安装命令零配置接入。附加功能包括代码索引与 BM25+向量混合搜索、MCP server、可选的本地 Ollama 摘要、密钥脱敏（33 种模式）、错误与失败段落完整保留，以及提供 gain 仪表盘查看节省情况。作者声明在一台工作站上长期测量得到 84.0% 的整体削减率。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PreToolUse/PostToolUse 钩子拦截并压缩 shell 与原生工具输出，本地记录 token 节省
- 支持 8 个 AI 编码代理（Claude Code/Codex/Gemini CLI/Qwen Code/OpenCode 等）
- 代码智能：本地索引、BM25+向量搜索、符号定位、调用图追踪、MCP server
- 精度保证：错误/失败段落不删、密钥先脱敏再过滤、可恢复完整输出

## 适用场景

- AI 编码代理会话中频繁产生大量命令输出，想压缩上下文占用
- 在本地追踪各项目、各命令族的 token 节省情况
- 通过 MCP 向代理提供代码库搜索与符号定位工具

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L20: Claude Code, Antigravity, Codex, Hermes, Pi, Gemini CLI, Qwen Code, and OpenCode can all dump massive command outpu
> L51: ecotokens installs hooks that intercept tool outputs before they reach the model. Two interception points are suppo
> L75: cargo install --git https://github.com/hansipie/ecotokens

## 星数曲线

```mermaid
xychart-beta
    title "hansipie/ecotokens 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 28
    line [21, 22, 23, 24, 26, 27, 27]
```

2026-11-25 21 → 2026-12-24 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4a07ab8ba528` · [字段定义](../../DATASET.md)*
