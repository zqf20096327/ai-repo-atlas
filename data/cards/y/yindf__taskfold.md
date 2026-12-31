# yindf/taskfold

⭐ 12 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yindf/taskfold) · [官网](https://www.npmjs.com/package/dsh-taskfold) · 个人维护 · 中文 README

**为 DeepSeek Harness 编码 agent 提供任务式上下文折叠的插件**

一个 DSH 插件：agent 自主在每个任务边界压缩上下文——工作被包裹在具名任务中，结束时整段折叠为一条带标题的摘要，原始消息完整归档并可用 fold_recall 按需取回。与 dsh 内置的 token 压力触发压缩互补组合，摘要写于原文仍在上下文时，保持前缀缓存友好。实测一个会话总 prompt token 减少 63.5%。通过 npm 包或 GitHub 分支安装，依赖 dsh 0.3.0-rc.5 版本门槛。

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

- task_begin/task_end 工具对：结束即折叠，摘要一次写成、不对摘要再摘要
- fold_recall 按需取回任意折叠的原始消息，完整归档不丢弃
- 折叠重写历史中段，保持系统提示与早前上下文的前缀缓存稳定
- minSpanTokens 门槛避免小折叠入不敷出，设置实时生效

## 适用场景

- 长时间编码 agent 会话避免上下文窗口填满
- 降低每次请求重复发送已完成工作历史的 token 成本
- 需要事后回查某段已完成工作原始内容时按需召回

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12:  DeepSeek Harness plugin
> L39: The agent compacts on its own initiative, at task boundaries — not when a token counter decides the window is nearl
> L113: Four agent tools (plus the hints above):

## 星数曲线

```mermaid
xychart-beta
    title "yindf/taskfold 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-31"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-02 11 → 2026-12-31 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ed1463776740` · [字段定义](../../DATASET.md)*
