# scope-recall/scope-recall-hermes

⭐ 543 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/scope-recall/scope-recall-hermes) · 组织维护

**为 AI 编码助手提供本地长期记忆的 SQLite 存储与召回工具**

本地优先的 AI 助手长期记忆层：对话捕获写入本地 SQLite 存储，结构化声明附带来源修订与文本片段引用；召回结合词法、结构化声明、日期与向量多通道，可选本地 ONNX 交叉编码器重排。支持 Hermes、Codex、Claude Code 等八个宿主接入单一存储，含作用域隔离、隐私脱敏、本地 Web UI 与导入导出备份。Python 3.11–3.14，PyPI 安装，捕获与词法检索无需模型 key。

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

- 多通道召回：词法 + 结构化声明 + 日期 + 向量，可选本地 ONNX 重排
- 声明引用确切来源修订与文本片段，未验证复述不覆盖所有者决策
- 八个宿主共享一个存储，各条目保持受众作用域与项目/worktree 边界
- 捕获与词法检索零 API 成本，含内联脱敏、定时隐私模式与机密清洗

## 适用场景

- 让多个本地 AI 编码代理共享同一份长期记忆存储
- 要求回答附带可验证来源引用的知识召回
- 本地隐私优先的记忆管理：脱敏、修正与删除

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Local-first, source-backed long-term memory for AI coding and desktop assistants.**
> L20: - **One store across eight hosts, strict isolation.** Connect Hermes, Codex, Claude Code, MiniMax Code, Antigravity
> L57:     I["Native Provider / Hooks / MCP"]

## 星数曲线

```mermaid
xychart-beta
    title "scope-recall/scope-recall-hermes 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 541 --> 544
    line [543, 542, 543]
```

2026-12-16 543 → 2026-12-18 543（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `359b83e09fc9` · [字段定义](../../DATASET.md)*
