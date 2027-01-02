# bigbigbo/damiao

⭐ 11 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bigbigbo/damiao) · 个人维护 · 中文 README

**macOS 本地优先的个人 AI 助手与多编码 agent 工作台**

运行在本地 macOS 用户账户下的个人 AI 助手：以单一主时间线承载活跃上下文，支持派生隔离的 side chat；后台跟踪待办、定时检查，事件变化时主动提醒；通过只读 connectors 汇集 GitHub/Jira/Slack 等信号并先行核实；记忆、人格与工作规则以 Markdown 文件存于 ~/.damiao/，可直接查看编辑；内置 Mini-Apps 机制可在工作台内即时构建轻量小应用。需 Node.js >=24、pnpm 与至少一个模型 provider 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一主时间线 + 隔离 side chat 的会话组织
- 只读 connectors 加持续感知的主动提醒机制
- 记忆/规则以本地 Markdown 文件存储（~/.damiao/），可读可编辑
- Mini-Apps：在工作台内即时构建轻量有状态小应用

## 适用场景

- 把分散在多个聊天会话中的日常工作集中到一条时间线管理
- 让 AI 后台跟踪 GitHub PR、Jira 工单等信号并只在需要决策时提醒
- 让助手长期记住个人偏好与工作规则并持续积累
- 在对话中随手生成小型个人工具页面

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A local-first personal AI companion for macOS — built to protect your attention, stay proactive, and grow with you
> L31: Damiao tracks your open loops, runs scheduled check-ins, and watches what matters in the background. When something
> L43: Damiao keeps its personality, working rules, and memory as **plain Markdown files** right on your machine (`~/.dami

## 星数曲线

```mermaid
xychart-beta
    title "bigbigbo/damiao 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 12
    line [4, 5, 6, 7, 8, 9, 10, 11, 11]
```

2026-12-16 4 → 2027-01-02 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f719f2892325` · [字段定义](../../DATASET.md)*
