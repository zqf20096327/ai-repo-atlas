# Kevin-Liu-01/Loop

⭐ 17 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Kevin-Liu-01/Loop) · [官网](https://loooooop.vercel.app) · 个人维护

**给 agent 技能维护者的自更新技能管理台：追踪来源并版本化每次刷新**

一个 Next.js Web 应用，用于管理会自动更新的 agent 技能：可浏览/导入/创建技能并跟踪其依赖来源（RSS/文档/GitHub 等），每日 cron 经 @vercel/queue 派发刷新任务，由研究型 agent 结合来源信号与网络搜索修订技能正文，每次刷新保存为不可变版本并记录摘要、日志与 diff。目录含 100+ 已验证技能；免费档限制 10 个技能、3 个自动化，Operator 订阅解锁（Stripe 计费）。依赖 Vercel AI Gateway、Supabase、Clerk 等托管服务，本地开发需配置环境变量与 Supabase 种子数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日 cron + 队列 worker 的自动刷新管线，研究型 agent 修订技能正文
- 每次刷新保存为不可变版本，附来源扫描、搜索轨迹、摘要与 diff
- Agent Studio 支持选择多模型 provider 并在安全沙箱运行 agent（Node.js/Python）
- 可附加 http/stdio MCP 服务器到 agent

## 适用场景

- 持续追踪外部资料来源并自动更新自己维护的 agent 技能
- 在沙箱中对技能目录运行 agent 并附加 MCP 服务器做测试
- 管理技能的版本历史与变更 diff 以审计每次自动更新

## 场景标签

`提示工程` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9:  An operator desk for agent skills that tracks sources, refreshes changes, and keeps every diff inspectable.
> L42: Loop does four jobs:
> L152: The Sandbox provisions a secure Vercel Sandbox session. The Agent Studio lets you choose a provider and model (Ver

## 星数曲线

```mermaid
xychart-beta
    title "Kevin-Liu-01/Loop 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-30 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a2f87ddbb7b7` · [字段定义](../../DATASET.md)*
