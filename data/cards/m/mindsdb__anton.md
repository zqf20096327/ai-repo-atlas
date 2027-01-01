# mindsdb/anton

⭐ 757 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mindsdb/anton) · [官网](https://mindsdb.github.io/anton/) · 组织维护

**可独立运行的开源自改进 agent，交任务即交付结果**

MindsHub 团队开源的 agent harness，既是 Cowork 工作区中的默认 agent，也可作为 CLI 独立在终端运行。用户描述目标后由 agent 自行规划步骤：发邮件、管理日历、定时报表、数据管道原型等；核心是一个可动态变成所需工具的执行暂存区，辅以凭证保险库（防止密钥暴露给 LLM）、隔离代码执行、多层记忆与持续学习。提供 web/桌面应用与 macOS/Linux/Windows 安装脚本，带数据源连接与匿名遥测开关。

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

- 单核 harness（执行暂存区）替代大量独立工具，动态变成任务所需工具
- 凭证保险库隔离密钥，隔离式代码执行环境
- 多层记忆与持续学习，随使用积累规则与经验（.anton/ 工作区）
- 自带 web_search/web_fetch 工具，支持任意 OpenAI 兼容端点

## 适用场景

- 把邮件清理、报表生成、日历管理这类事务交给 agent 处理
- 连接数据库/Gmail 等数据源并提问、做数据管道原型
- 在终端中独立运行一个可执行任务的个人 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: Anton is the open-source agentic harness that powers **MindsHub Cowork** — a self-improving AI agent you can hand a
> L88: - **Multi-layer memory & continuous learning** — session, semantic, and long-term knowledge. Anton remembers what i
> L119: A big part of what makes Anton work is that it doesn't need a huge collection of separate tools for web, DB, files

## 星数曲线

```mermaid
xychart-beta
    title "mindsdb/anton 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 752 --> 758
    line [753, 754, 755, 754, 755, 756, 757, 757]
```

2026-12-03 753 → 2027-01-01 757（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `42dc93c664fb` · [字段定义](../../DATASET.md)*
