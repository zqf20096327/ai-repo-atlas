# alpertarhan/pi-smart-compact

⭐ 42 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/alpertarhan/pi-smart-compact) · [官网](https://www.npmjs.com/package/pi-smart-compact) · 个人维护

**Pi Coding Agent 的有状态上下文压缩扩展：跨长会话追踪决策与未完成工作**

面向 Pi Coding Agent 的扩展包，将长会话中的代码、命令与对话压缩为包含约束、已完成项、未完成项与下一步的工作集；Block 引擎为规则、决策与问题分配跨压缩的稳定 ID，并用代码核对模型提议的证据，仅当引用消息支持时才将声明归入 Done。本地清理以标记替换旧工具输出，可用 smart_context 搜索归档原文。默认在上下文达 80% 且空闲时触发压缩，提供 undo 备份恢复。可选 Session 导航与 Memory 项目记忆包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Block 引擎为决策与问题分配稳定 ID 并核验证据归属
- 本地清理替换旧工具输出为标记，不调用模型，可搜索归档原文
- 上下文达 80% 且空闲时自动触发压缩，10 分钟冷却限制
- undo 备份可在新会话恢复压缩前对话

## 适用场景

- 长编码会话中保留决策记录与未完成事项，压缩后继续工作
- 需要回溯压缩前的工具输出证据时按字面搜索归档
- 多分支会话中通过 anchor/pivot 回到里程碑并交接上下文

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The context compiler for Pi Coding Agent.**
> L29: pi install npm:pi-smart-compact
> L9: Smart Compact compiles hours of code, commands and conversation into a

## 星数曲线

```mermaid
xychart-beta
    title "alpertarhan/pi-smart-compact 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-27", "2027-01-01"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-12-03 40 → 2027-01-01 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5e0fd118f1fa` · [字段定义](../../DATASET.md)*
