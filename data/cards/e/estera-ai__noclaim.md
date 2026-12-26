# estera-ai/noclaim

⭐ 5 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/estera-ai/noclaim) · [官网](https://www.npmjs.com/package/noclaim) · 个人维护

**拦截 LLM Agent 谎称“已完成”却未调用工具的回复，并强制补调工具**

面向聊天型 LLM Agent 的发送前守卫库：在回复送达客户前用一次小型模型调用判断回复是否声称了某个动作，若无对应工具调用则用 Agent 自身的模型强制生成该工具调用，由用户代码执行工具并据此重写回复。零依赖、TypeScript 类型内置、MIT 许可；通过任意 OpenAI 兼容 API 的 `complete` 函数接入，不执行工具，检测不确定时放行并报告 `unclear`。检查需缓冲完整回复，文本回复不能逐 token 流式输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发送前检测虚假的“已完成”回复并强制补调工具
- 兼容任何 OpenAI 兼容 API（OpenAI SDK、OpenRouter、Vercel AI Gateway、Azure、fetch）
- 零依赖，仅 ESM，不代为执行工具，只返回解析后的调用
- 附带可复现基准与公开示例 Agent（bench/ 与 examples/）

## 适用场景

- 客服 Agent 在后续轮次漏调工具时拦截虚假承诺
- 上线前验证不同模型在自有 Agent 上的失败率
- 对工单类流程强制回执必须由工具调用背书

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L33: noclaim is a small guard that sits between your agent and the customer. It
> L43: - Works with any OpenAI-compatible API: OpenAI SDK, OpenRouter, Vercel AI Gateway, Azure, plain `fetch`
> L61: `complete` is the only integration point: a function that takes a chat

## 星数曲线

```mermaid
xychart-beta
    title "estera-ai/noclaim 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-24 5 → 2026-12-26 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fc8b5c4866f2` · [字段定义](../../DATASET.md)*
