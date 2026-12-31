# mirkofr/FERNme

⭐ 28 · Python · NOASSERTION · 推送 2026-10-27 · [GitHub](https://github.com/mirkofr/FERNme) · [官网](https://www.fernme.dev) · 个人维护

**面向 AI agent 的零 LLM 调用个性化记忆引擎**

以模糊加权图和 Hebbian 更新实现 agent 用户建模记忆层：写入为图运算，不消耗 LLM 调用；提示卡只存相对群体先验的偏差，随记忆增长保持约 40 token 的固定大小。每条记忆可查看、解释（why）、编辑、导出、删除，默认拒绝跨站点共享。检索用扩散激活，可选 propose-only 的 LLM 增强（人工确认才入库）。Python 3.10+，pip 安装，附带 MCP 服务供 Claude Code 等客户端使用，基准数据均来自合成数据流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入记忆为图运算，零 LLM 调用
- 提示卡 token 数固定约 40，不随记忆量增长
- 用户可查看/编辑/删除记忆，按站点隔离、默认拒绝共享
- 附 MCP 服务与插件，可从 Claude Code、Codex 等 MCP 客户端调用

## 适用场景

- 为服务多个用户的 agent 添加可持久化的个性化记忆
- 在控制 LLM 调用成本的前提下给 agent 加长期记忆
- 需要用户可审查、可删除自身画像的场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Memory for AI agents that costs zero LLM calls to write, keeps the prompt small no matter how much it remembers, a
> L43: Use it from Claude Code, Codex, or any MCP client: run `fernme-mcp`, or add the
> L49: Most agent memory is **written by an LLM on every turn** (expensive, hallucination-prone), **evaluated on question-

## 星数曲线

```mermaid
xychart-beta
    title "mirkofr/FERNme 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-02 27 → 2026-12-31 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2b74b9be715e` · [字段定义](../../DATASET.md)*
