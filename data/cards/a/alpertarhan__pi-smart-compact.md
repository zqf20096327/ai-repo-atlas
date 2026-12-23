# alpertarhan/pi-smart-compact

⭐ 41 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/alpertarhan/pi-smart-compact) · [官网](https://www.npmjs.com/package/pi-smart-compact) · 个人维护

**Pi Coding Agent 的上下文压缩扩展：跨长会话保留决策与待办**

面向 Pi Coding Agent 的扩展包，将长时间编码会话中的决策、已完成的修复与未完成工作压缩为供下一轮使用的工作集，并为条目分配稳定 ID、用代码规则校验模型提议的变更。清理过程本地运行、不调用模型；压缩按上下文占用（默认 80%）与冷却时间触发，渲染时适配目标模型的 token 预算。需要 Pi 1.6.1+ 与 Node.js 22.19+，另提供 Session 导航与 Memory 记忆两个可选包。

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

- Block 引擎为决策/规则/问题分配稳定 ID 并对照引用消息校验
- 本地清理不调用模型，可用 smart_context 搜索归档工具输出并读取原文
- 自动压缩阈值 80% 上下文占用，10 分钟冷却；支持 undo 备份恢复
- 提供 Session 锚点导航与 Memory 项目记忆两个独立可选包

## 适用场景

- 长编码会话中让 agent 保留已定决策与未完成事项
- 压缩后需要检索归档的工具输出原文作为证据
- 在新会话间进行带上下文的 handoff 交接

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The context compiler for Pi Coding Agent.**
> L9: Smart Compact compiles hours of code, commands and conversation into a
> L28: pi install npm:pi-smart-compact

## 星数曲线

```mermaid
xychart-beta
    title "alpertarhan/pi-smart-compact 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-11-24 40 → 2026-12-23 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fb817be49197` · [字段定义](../../DATASET.md)*
