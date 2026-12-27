# mindsdb/anton

⭐ 756 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mindsdb/anton) · [官网](https://mindsdb.github.io/anton/) · 组织维护

**开源自改进 agent，终端独立运行或作为 Cowork 默认 agent**

Anton 是驱动 MindsHub Cowork 的开源 agentic harness，也可在终端独立运行。用户描述目标结果，agent 自行规划并执行步骤：发送邮件、管理日历、自动报告、数据管道原型、系统管理等。核心机制包括凭证保险库（防止密钥暴露给 LLM）、隔离代码执行 scratchpad、多层记忆与持续学习（session/semantic/长期知识），以及 web_search/web_fetch 两个内置 web 工具，其执行方式取决于所配 LLM provider。提供 Web/macOS/Windows 应用与 CLI 安装脚本，MIT 许可，默认发送带安装 ID 的使用事件，可通过环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一执行 scratchpad 动态承担 web/数据库/文件等任务，无需大量独立工具
- 多层记忆：episodic 会话记忆、rules.md 行为规则、lessons.md/topic 事实知识
- web_search/web_fetch 按 provider 路由：Anthropic/OpenAI 原生工具或 Exa/Brave 回退
- 凭证保险库防止 secrets 暴露给 LLM，配合隔离代码执行环境

## 适用场景

- 用自然语言让 agent 完成邮件清理、日历管理、定时报告等实际事务
- 连接 Gmail/Postgres 等数据源做查询与数据分析仪表盘
- 让 agent 自己编写并部署 WhatsApp/Telegram 集成
- 在终端作为独立 CLI agent 处理一次性或定时工作流

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L14: Anton is the open-source agentic harness that powers **MindsHub Cowork** — a self-improving AI agent you can hand a
> L88: - **Credential vault** — prevents secrets from being exposed to LLMs.

## 星数曲线

```mermaid
xychart-beta
    title "mindsdb/anton 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 752 --> 757
    line [756, 755, 753, 754, 755, 754, 755, 756, 756]
```

2026-11-28 756 → 2026-12-27 756（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `bb7817363ca9` · [字段定义](../../DATASET.md)*
