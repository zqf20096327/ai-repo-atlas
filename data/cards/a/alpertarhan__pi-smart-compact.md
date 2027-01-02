# alpertarhan/pi-smart-compact

⭐ 42 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/alpertarhan/pi-smart-compact) · [官网](https://www.npmjs.com/package/pi-smart-compact) · 个人维护

**Pi 编码代理的有状态上下文压缩扩展**

面向 Pi Coding Agent 的扩展：将长时间会话中的代码、命令与对话编译为工作集，保留决策、已完成的修复与待办事项，并为每条记录维护稳定 ID 与证据核对。压缩由模型提议、代码校验证据；清理在本地运行且不调用模型，归档的工具输出可按需检索原文。支持自动触发（上下文达 80% 时）、手动压缩、备份恢复，可选 Session 导航与 Memory 记忆包。需 Pi 1.6.1+ 与 Node.js 22.19+。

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

- 模型提议、代码核对证据的 Block 引擎，为决策与问题维护跨压缩的稳定 ID
- 本地清理不调用模型，归档输出可通过 search/read 按需取回原文
- 上下文达 80% 时自动请求压缩，带 10 分钟冷却与备份/undo 恢复
- 可选 Session 锚点导航与 Memory 项目记忆包

## 适用场景

- 长时间编码会话中保留关键决策与待办，避免压缩后丢失
- 压缩后仍需检索早期工具输出原文验证结论
- 跨会话交接：用锚点与 handoff 摘要开启新会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The context compiler for Pi Coding Agent.**
> L9: Smart Compact compiles hours of code, commands and conversation into a
> L29: pi install npm:pi-smart-compact

## 星数曲线

```mermaid
xychart-beta
    title "alpertarhan/pi-smart-compact 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-27", "2027-01-02"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-12-04 40 → 2027-01-02 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4553c536f050` · [字段定义](../../DATASET.md)*
