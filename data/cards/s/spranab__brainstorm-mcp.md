# spranab/brainstorm-mcp

⭐ 76 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/spranab/brainstorm-mcp) · [官网](https://www.npmjs.com/package/brainstorm-mcp) · 个人维护

**让多个 LLM 多轮互相辩论并给出结构化结论的 MCP 服务器**

以 MCP 服务器形式运行，在编辑器/Agent 环境内组织 GPT、Gemini、DeepSeek、Claude 与本地 Ollama 等模型进行多轮辩论，各模型交叉批评对方回答，最终输出三要点综合结论（推荐、关键权衡、最大分歧）。提供三种运行模式：hosted 模式复用宿主环境已有模型、无需 API key；API 模式直连各厂商并行调用；CLI 模式调用 claude/codex 等代理 CLI 走订阅额度。另有 quick 模式、多模型代码评审和红队/苏格拉底辩论风格。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hosted/API/CLI 三种模式，hosted 模式零 API key
- 多轮辩论与并行执行，单模型失败不中断
- 7 个 MCP 工具：brainstorm、brainstorm_quick、brainstorm_review、add_provider 等
- PATH 上的代理 CLI 启动时自动注册，可用订阅替代 API 计费

## 适用场景

- 在设计决策前让多个模型就 GraphQL vs REST 这类问题互相辩论
- 对一段 git diff 做多模型安全与正确性评审
- 用已有的 Claude Code/Codex 订阅跑多模型对比，不产生 API 费用

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: brainstorm-mcp runs multi-round debates between GPT, Gemini, DeepSeek, Claude
> L44: - **API mode** — Direct model API calls with parallel execution across OpenAI, Gemini, DeepSeek, Groq, Ollama
> L244: |`brainstorm`|Multi-round debate between AI models (API or hosted mode)|readOnly|

## 星数曲线

```mermaid
xychart-beta
    title "spranab/brainstorm-mcp 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-14", "2026-12-25"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 76]
```

2026-11-26 74 → 2026-12-25 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ac851650f731` · [字段定义](../../DATASET.md)*
