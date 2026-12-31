# sowmithreddy-th/clonaar-memory

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sowmithreddy-th/clonaar-memory) · [官网](https://sowmithreddy-th.github.io/clonaar-memory/) · 个人维护

**为 AI 记忆提供逐条隐私分级过滤：shared/private/never_store**

在事实写入记忆库之前进行分类的过滤层：每条关于个人的事实被判定为 shared（可告知他人助手）、private（仅本人可见）或 never_store（不保存），并附原因。固定格式的机密（卡号、PIN、API key）在模型调用前即被拒绝；模型失败或超时则保守地保持 private。提供两种模式：单次请求与默认的双重检查（对小模型更稳）。以 npm 包（filter/tools/mcp）与 Python 包发布，可置于 LangGraph、Mem0 或自建数据库之前。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐条事实三级隐私判定（shared/private/never_store）并返回原因
- 固定格式机密在模型调用前被模式检查拦截
- 可置于 LangGraph、Mem0 或自有数据库之前的存储过滤层
- 含 @clonaar/mcp 为 Claude、Cursor 等 MCP 应用提供本地私有记忆

## 适用场景

- AI 助手保存用户事实前做隐私分级，避免跨应用泄露
- 多用户助手之间按 shared 授权互相询问他人信息
- 为 Claude/Cursor 等本地应用接入带隐私过滤的记忆服务器

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A privacy filter for AI memory. Before a fact about a person is saved, it's placed <code>shared</code>, <code>priva
> L20: all. It sits in front of any memory store: LangGraph, Mem0 or your own database.
> L80: - **Already using LangGraph?** Put the filter in front of its store in about 10 lines

## 星数曲线

```mermaid
xychart-beta
    title "sowmithreddy-th/clonaar-memory 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-21 4 → 2026-12-31 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `62fe655b7007` · [字段定义](../../DATASET.md)*
