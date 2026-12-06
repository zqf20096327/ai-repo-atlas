# coder/ai-tokenizer

⭐ 65 · TypeScript · NOASSERTION · 推送 2026-11-04 · [GitHub](https://github.com/coder/ai-tokenizer) · [官网](https://coder.github.io/ai-tokenizer/) · 个人维护

**JS/TS 令牌计数库：为使用 Vercel AI SDK 的开发者离线估算 token**

TypeScript 编写的分词器库，无 WASM 依赖，用于在本地估算各模型的 token 数。提供 AI SDK 工具与消息 schema 的计数接口，也可按具体 encoding 手动计数；Claude 系列提供四个 encoding，声称与 Anthropic count_tokens API 在 93 条测试文本上完全一致。README 附带对约 80 个模型的准确率对照表（百分比表示计数误差范围），并标注存在未覆盖的边界情形。安装与运行依赖 bun/Node 生态，以 MIT 协议发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Vercel AI SDK 工具与消息 schema 的 token 计数
- 无 WASM，跨平台可移植；四个 Claude encoding 离线计数
- 附带约 80 个模型在 ~500/~5k/~50k token 下的准确率对照表
- encoding 按需导入，每个 2-8MB

## 适用场景

- 在发送请求前本地估算 prompt 的 token 用量
- 为 AI SDK 应用实现按 token 计费或截断逻辑
- 离线统计 Claude/OpenAI 等模型的 token 数

## 场景标签

 · 领域:LLM 基础设施/开发工具

## 证据(README 行号)

> L7: A faster than tiktoken tokenizer with first-class support for Vercel's AI SDK.
> L9: - Supports the AI SDK tool and message schema
> L55: Anthropic changed its tokenizer at Claude Opus 4.7. Four encodings count Claude tokens offline. Each one is named a

## 星数曲线

```mermaid
xychart-beta
    title "coder/ai-tokenizer 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-28", "2026-12-05", "2026-12-06"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 65]
```

2026-11-06 62 → 2026-12-06 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `53b3eebebff6` · [字段定义](../../DATASET.md)*
