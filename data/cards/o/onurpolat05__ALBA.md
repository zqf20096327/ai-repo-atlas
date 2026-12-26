# onurpolat05/ALBA

⭐ 25 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/onurpolat05/ALBA) · 个人维护

**把 Claude Code 配置为带持久记忆的个人 AI 助手**

ALBA 是一组 bash 脚本与 markdown 模板，通过交互式 /setup（7 个问题、约 10 分钟）将 Claude Code 配置为跨会话的个人 AI 助手：三层文件记忆（state/knowledge/projects）、9 个内置技能、6 个自动 hook、错误与经验自动记录。面向开发者、PM、研究者、创始人、内容创作者等多种角色，含 5 个示例配置。依赖 Claude Code v2.1.218+、Git，hook 解析 JSON 需 jq；无包管理器与构建步骤，支持 Windows（Git Bash）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层文件记忆跨会话保留，Git 追踪、零依赖
- 9 个内置技能（/start、/research、/reflect 等）与 6 个事件 hook 自动配置
- /setup 交互式向导，支持 5 种角色示例配置
- tools/doctor.sh 配置健康检查

## 适用场景

- 为每天使用 Claude Code 的会话保留优先级与上下文
- 自动记录错误与解决方法避免重复踩坑
- 按角色（开发/PM/研究）定制个人工作流代理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: ALBA transforms Claude Code into a **personal AI agent** that remembers your priorities, learns from your mistakes,
> L27: Answer 7 questions. ALBA builds a personalized agent system with persistent memory, automated workflows, and self-i

## 星数曲线

```mermaid
xychart-beta
    title "onurpolat05/ALBA 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-27 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f3bd719c7ff7` · [字段定义](../../DATASET.md)*
