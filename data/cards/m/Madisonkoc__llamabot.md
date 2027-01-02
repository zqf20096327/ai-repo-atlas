# Madisonkoc/llamabot

⭐ 583 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Madisonkoc/llamabot) · [官网](https://madisonkoc.github.io/llamabot/) · 个人维护

**Windows 桌面应用：把聊天消息路由到本地大模型**

面向 Windows 10/11 的桌面应用，功能是把聊天消息路由到本地运行的语言模型，附带工具调用（tool calling）与会话记忆。用户可按任务创建路由配置（route profile）并绑定模型与工具集；提供路由日志、会话历史面板、工具调用检查器（查看实际调用与响应）以及带记忆快照的会话导出，用于归档与审计。README 以一名系统管理员的访谈形式展示使用流程，未给出命令行安装方式，仅提供安装包与参考页面链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将聊天消息按路由配置分发到本地语言模型
- 支持工具调用并提供调用检查器查看实际 invocation 与响应
- 会话记忆存储、历史面板与带记忆快照的导出
- 按任务类型创建路由配置并绑定模型与工具集

## 适用场景

- 在本地机器上处理内部支持工单分派与回复起草，不外发数据
- 按工单类型绑定不同模型和工具集，统一归档会话记录
- 排查工具调用参数错误并审计模型的实际调用过程

## 场景标签

`聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: A systems administrator at a mid-sized logistics firm, using Llamabot for eight months to route internal support ti
> L32: I create a dedicated route profile first, then bind it to a specific model and tool set. The route builder walks yo
> L60: Llamabot is a desktop application for routing chat to local language models. Model names and formats referenced bel

## 星数曲线

```mermaid
xychart-beta
    title "Madisonkoc/llamabot 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 636
    line [44, 185, 264, 377, 439, 504, 564, 583, 583]
```

2026-12-24 44 → 2027-01-02 583（+539）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `3c89f812bf29` · [字段定义](../../DATASET.md)*
