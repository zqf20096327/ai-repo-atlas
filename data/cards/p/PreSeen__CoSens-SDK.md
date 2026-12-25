# PreSeen/CoSens-SDK

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/PreSeen/CoSens-SDK) · [官网](https://cosens.ai) · 个人维护 · 中文 README

**OpenAI/Agents 执行记录 SDK：沉淀可复用 Recipe 与记忆**

CoSens 的 Python 与 TypeScript SDK，提供 Task/Execution/Revision 原子函数，将确认的任务证据转为可复用的 Recipe。支持两种模式：默认云模式将证据文件发送至 CoSens RSI 网关（CN/US 区域可选），本地模式在本机以 SQLite 队列运行 Worker。提供 OpenAI 客户端包装器，在 Responses 与 Chat Completions 调用中加入上下文检索、Memory 与 Recipe 工具；Agent 自主决定是否学习，可通过 learning 参数禁用。需 Node.js 22.12+ 或 Python 3.10+，需自备模型凭据与 COSENS_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cloud/Local 双模式：网关发送或本地 SQLite Worker 运行
- OpenAI 客户端包装器：为 create 调用注入记忆召回与工具处理
- 默认提供 8 个 Agent 工具（memory_recall/write/delete、recipe_get、execution_create 等）
- Recipe 生成含澄清提问、Rubric 评分与可选 Exa 网络搜索

## 适用场景

- 把用户反复修正的任务方法沉淀为可复用 Recipe
- 为 Agent 应用添加跨会话记忆与经验学习
- 对已完成任务做无人值守的自动化评估

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: CoSens turns confirmed task evidence into reusable Recipes. The SDK is available in TypeScript and Python. Both prov
> L19: ## OpenAI client wrapper

## 星数曲线

```mermaid
xychart-beta
    title "PreSeen/CoSens-SDK 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-16", "2026-12-25"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-28 17 → 2026-12-25 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `de8f7d1c43d1` · [字段定义](../../DATASET.md)*
