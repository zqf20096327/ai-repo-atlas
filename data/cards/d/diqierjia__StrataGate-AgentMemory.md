# diqierjia/StrataGate-AgentMemory

⭐ 123 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/diqierjia/StrataGate-AgentMemory) · 个人维护 · 中文 README

**DeepSeek Harness 的跨会话分层记忆插件**

为 DeepSeek Harness 代理提供跨会话记忆管理：以每日 Markdown 笔记恢复近期工作，对话按 Block 保存 L0–L5 六级视图，旧对话逐步精简而 L5 原文可按需展开；重要事实抽取为带来源的 Events 并组织成 Topic 目录，可选知识图谱、语义向量检索与重排序。回答前进行证据充分性检查，只有最终答案实际使用的 Events 才更新权重。README 报告在 LoCoMo conv-26 的 152 题评测中均判准确率 80.46%（Mem0 base 为 63.22%），并注明该结果基于 R8 配置。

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

- 对话 Block 六级视图（L0–L5），旧对话精简且 L5 原文可展开
- 重要信息成为带逐字来源引用的 Events，支持提及时间与发生时间区分
- 证据门：检索证据不足时代理继续搜索或明确说明不确定性
- 仅最终答案实际使用的 Events 增加采用计数

## 适用场景

- 让代理在新会话中恢复之前的项目进度与下一步事项
- 回溯历史对话中决策、约束与变更的原始出处
- 管理代理长期积累的偏好与需求信息

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: StrataGate is a cross-session memory plugin for DeepSeek Harness. Daily notes help resume recent work, layered conve
> L45: ## Quick start: DeepSeek Harness
> L65: StrataGate preserves conversation sources while organizing recent work and lasting information; when answering, the

## 星数曲线

```mermaid
xychart-beta
    title "diqierjia/StrataGate-AgentMemory 星数(近 14 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 114 --> 125
    line [116, 115, 116, 117, 118, 119, 120, 123, 124, 122, 121, 122, 123, 123]
```

2026-11-10 116 → 2026-12-09 123（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ff0244e8b137` · [字段定义](../../DATASET.md)*
