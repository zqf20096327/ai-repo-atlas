# Neal006/deja

⭐ 14 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Neal006/deja) · [官网](https://www.npmjs.com/package/dejactx) · 个人维护

**给 coding agent 降输入费用的本地代理：去重与缓存感知上下文衰减**

deja 是位于编码 agent 与 LLM API 之间的本地代理（npm 包名 dejactx），通过 LZ77 式反向引用去重重复的工具输出，并用 ski-rental 成本模型决定何时将陈旧内容替换为可恢复的 stub，同时保持 prompt cache 前缀命中。在 51 个 Claude Code 会话回放中输入费用减少约 30%。提供 audit/stats/statusline 等命令，支持 Anthropic 与 OpenAI 兼容格式，零运行时依赖，需 Node 20+。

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

- LZ77 式去重：以会话为字典生成反向引用，不破坏 prompt cache 前缀
- ski-rental 成本模型的缓存感知上下文衰减（decay/eviction）
- npx dejactx audit 基于本地历史估算各策略费用
- 支持 Anthropic API 与 OpenAI 兼容格式，可作库（dejaFetch）内嵌使用

## 适用场景

- 降低 Claude Code 等编码 agent 的 API 输入 token 费用
- 审计本地历史会话中陈旧上下文造成的成本
- 包装 OpenAI 兼容 agent（aider/Cline/Codex 等）做上下文压缩
- 在自有 agent 中以 dejaFetch 进程内改写请求

## 场景标签

 · 领域:LLM 基础设施/上下文与成本优化

## 证据(README 行号)

> L53: deja is a local proxy between your agent and the Anthropic API (`ANTHROPIC_BASE_URL`). It has two engines.
> L127: deja also understands the OpenAI Chat Completions format, so it works with Cline, Roo, OpenCode, aider, Continue, 

## 星数曲线

```mermaid
xychart-beta
    title "Neal006/deja 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-11-30 15 → 2026-12-29 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e86b2fcf25d1` · [字段定义](../../DATASET.md)*
