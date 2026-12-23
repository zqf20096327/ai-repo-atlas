# Himanshu-Sangshetti/knowledge-factory

⭐ 6 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Himanshu-Sangshetti/knowledge-factory) · 个人维护

**让团队 agent 从每次纠正中沉淀知识的 LangChain 工厂**

基于 LangChain 构建的知识工厂：日间团队与 agent 协作，对话全程被追踪到 LangSmith；夜间由 reader agent 从对话中捕捉纠正与挫败点，Deep Agent 归因聚类并撰写修复，通过 LangSmith 实验对比验证后交 owner 审批。知识按 workflow/domain/standard work/memory 四类沉淀，按公司/团队/个人/agent 四层权限分发。安装方式为在 Claude Code、Codex 或 OpenCode 中粘贴指令由 agent 完成，需要 LangSmith API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 夜间循环：捕捉纠正→Deep Agent 归因→实验验证→审批分发
- 知识四类沉淀：workflow、domain、standard work、memory
- 公司/团队/个人/agent 四层知识可见性隔离
- 仅重复出现的错误才写入（2 次以上对话或 3 个以上时刻）

## 适用场景

- 让团队 agent 从日常纠正中自动积累工作流与领域知识
- 按团队与个人权限隔离地共享 agent 知识
- 用 LangSmith 实验验证修复是否有效后再上线

## 场景标签

`Agent 框架` `知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Built on LangChain
> L29:  The architecture. During the day, people work with their agents, which are traced to LangSmith. Every night the fa

## 星数曲线

```mermaid
xychart-beta
    title "Himanshu-Sangshetti/knowledge-factory 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-13 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `a4e384b5bc46` · [字段定义](../../DATASET.md)*
