# PreSeen/CoSens-SDK

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/PreSeen/CoSens-SDK) · [官网](https://cosens.ai) · 组织维护 · 中文 README

**给 Agent 开发者用的 CoSens SDK：把任务执行记录沉淀为可复用 Recipe**

CoSens 的官方 SDK，提供 TypeScript 与 Python 两种实现。开发者通过 RSIClient 将 OpenAI 客户端执行的任务证据（轨迹、交付物、反馈）提交到 CoSens，Worker 分析证据、从 Memory 检索经验、提取规则并与现有 Recipe 对比回放，发布通过测试的 Recipe。默认走云网关（CN/US 区域），也可本地运行 Worker（本地 SQLite 队列，发布仍需网关）。含 OpenAI 客户端包装器、直接 RSI 客户端、澄清问答与无人值守评估模式；README 明确说明模型指令非强制同意检查、集成测试使用脚本化模型响应。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI Python/Node 客户端包装器，为 Responses 与 Chat Completions 调用增加上下文检索与工具处理
- Task/Execution/Revision API 将执行证据转化为经 Rubric 测试的 Recipe
- 云端（区域网关）与本地 Worker 双模式，本地使用 SQLite 队列
- Agent 工具集：Memory 读写删除、Recipe 获取、Execution 创建查询

## 适用场景

- 让 Agent 从用户反馈中学习可复用的任务方法并沉淀为 Recipe
- 为 OpenAI 客户端应用增加记忆检索与任务学习能力
- 手动提交任务轨迹做执行审计与规则提取
- 无人值守模式下批量评估 Recipe 回放

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: CoSens turns confirmed task evidence into reusable Recipes. The SDK is available in TypeScript and Python. Both prov
> L19: ## OpenAI client wrapper
> L23: For OpenAI Python and Node clients, `cosens(client, ...)` adds context retrieval and CoSens tool handling to Respon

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `83c0519a3d82` · [字段定义](../../DATASET.md)*
