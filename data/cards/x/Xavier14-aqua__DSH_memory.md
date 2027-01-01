# Xavier14-aqua/DSH_memory

⭐ 20 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Xavier14-aqua/DSH_memory) · 个人维护 · 中文 README

**给 QQbridge+DSH QQ 机器人提供本地长期记忆的插件**

面向 QQbridge + DeepSeek Harness（DSH）的第三方本地长期记忆插件：提供按需只读的 memory_context 检索工具，并用独立 worker 将近期聊天整理为日常摘要、长期事件、成员事实和动态人设。按会话作用域隔离过滤，具备 JSON Schema 补丁校验、事务写入、审计回滚、批处理队列与离线测试（开发基线 116/116）。零 npm 运行时依赖，Node.js >=22.13.0，仅验证过 Windows 10/11 与特定 QQbridge/DSH 版本。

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

- 按需只读 memory_context 工具，闲聊不整库注入
- 独立 worker 批处理生成日常摘要、长期事件、成员事实与动态人设
- JSON Schema 补丁、事务写入、审计与整批回滚
- 提供 DSH 安装/卸载脚本、doctor 诊断与离线测试

## 适用场景

- 为接入 QQ 的 DSH QQ Agent 添加群聊/私聊长期记忆
- 按会话隔离存储群规、成员关系与历史事件并按需召回
- 需要审计与回滚能力的本地聊天记忆整理流水线

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: 面向 QQbridge + DeepSeek Harness（DSH）的本地长期记忆插件。它提供一个按需只读的
> L29: memory 插件运行在 DSH 内部，因此能读取 DSH 提供的可信 `exec.agent.id`。它还会使用 QQbridge

## 星数曲线

```mermaid
xychart-beta
    title "Xavier14-aqua/DSH_memory 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-02 19 → 2027-01-01 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0186216ebb45` · [字段定义](../../DATASET.md)*
