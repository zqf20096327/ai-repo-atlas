# skyfireitdiy/Jarvis

⭐ 162 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/skyfireitdiy/Jarvis) · 组织维护 · 中文 README

**面向开发者的本地多 Agent 协作式 AI 开发平台**

以 CLI、Web 网关和 Python SDK 三种方式访问，覆盖单人单 Agent、单人多 Agent、多人单 Agent、多人多 Agent 四种协作模式。内置符号数据库与影响分析、多 Agent YAML 编排、JWT 多用户认证与 ACL 权限、跨节点分布式部署、方法论沉淀与分层记忆、MCP 集成、定时任务与无人值守运行。安装依赖 Python 3.12 与 uv；多用户协作仅经 Web 接口提供，Docker 与 jarvis-daemon 为可选组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整覆盖人 × Agent 两个维度的四种协作模式
- SQLite 符号数据库 + 图遍历做影响分析与风险评估
- 多用户 JWT 认证、ACL 权限与多节点分布式网关
- 技能自动发现：LLM 评估 SkillHub 候选技能并自动安装

## 适用场景

- 用多个 Agent 组成开发/测试/部署流水线
- 团队共享同一个 Agent 并做权限隔离协作
- 做安全扫描、C→Rust 迁移等专项自动化任务
- 把 Agent 接入 CI/CD 定时无人值守运行

## 场景标签

`多智能体` `Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L26: Jarvis 是一个面向开发者的 **协作式 AI 开发平台**。它不只是对话工具，还能真正进入工作流：读代码、改代码、执行工具、管理上下文、复用经验，并在关键节点保持可控。
> L43: ### 协作模式（四象限）
> L48: |**单人多 Agent**|一人驱动一个团队|编排网络（devteam）、Agent 间通信（群聊/点对点）、多面板同屏操作|

## 星数曲线

```mermaid
xychart-beta
    title "skyfireitdiy/Jarvis 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 154 --> 163
    line [155, 156, 157, 158, 159, 160, 161, 162, 162]
```

2026-12-02 155 → 2026-12-31 162（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8038a7cab010` · [字段定义](../../DATASET.md)*
