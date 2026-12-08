# diqierjia/StrataGate-AgentMemory

⭐ 123 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/diqierjia/StrataGate-AgentMemory) · 个人维护

**为 DeepSeek Harness 提供跨会话分层记忆的插件**

StrataGate 是 DeepSeek Harness 的跨会话记忆插件，将对话按 Block 封存为 L0–L5 六级视图，旧对话逐级精简且原始记录可按需展开；每日笔记记录进展与待办，重要信息提炼为带来源链接的 Event 并组织成 Topic 目录，可选启用知识图谱、语义向量检索与重排序。回答前经证据门校验证据充分性，仅最终答案实际使用的 Event 增加采纳计数。通过 dsh plugin 命令安装，以 npm 包分发。README 给出 LoCoMo conv-26 子集上的评估数据（152 题，判定均值 80.46%）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话记忆 Block 保留 L0–L5 六级视图，旧内容精简但原始记录可展开
- 重要信息成为带来源引用的 Event，按 Topic 目录浏览与定位
- 证据门：检索证据不足时继续搜索或明示不确定性
- 仅最终答案实际使用的 Event 才更新权重（采纳计数与衰减）

## 适用场景

- 让 agent 在多会话间延续项目进展与历史决策
- 回忆早期讨论时按目录和来源追溯原始上下文
- 控制长对话注入 token 预算（默认约 900 token 自动召回）

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: StrataGate is a cross-session memory plugin for DeepSeek Harness. Daily notes help resume recent work, layered conve
> L45: ## Quick start: DeepSeek Harness

## 星数曲线

```mermaid
xychart-beta
    title "diqierjia/StrataGate-AgentMemory 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 114 --> 125
    line [116, 115, 116, 117, 118, 119, 120, 123, 124, 122, 121, 122, 123, 123]
```

2026-11-08 116 → 2026-12-08 123（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `301ca9dff067` · [字段定义](../../DATASET.md)*
