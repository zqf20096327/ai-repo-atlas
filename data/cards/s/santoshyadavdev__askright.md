# santoshyadavdev/askright

⭐ 11 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/santoshyadavdev/askright) · [官网](https://askright.dev/) · 个人维护

**本地提示词教练：分析你给 AI 编码代理的提问并改进**

askright 是一个本地运行的 CLI 工具，读取 Claude Code、Copilot CLI、Grok Build（原 Cursor）与 Codex 的历史记录，找出导致纠正、重试或模糊结果的提示词，并给出改进建议。数据全部留在本机，密钥以 [REDACTED] 替换。提供 Angular 仪表盘、24 小时摘要报告、AGENTS.md 建议生成（可一键采纳）、以及 Claude Code 插件实现逐条自动捕获。团队模式下可自建 Node+Postgres 服务器汇总趋势，默认只发送脱敏统计摘要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Claude Code / Copilot CLI / Grok Build / Codex 本地历史并按 git 仓库归档提示词
- Claude Code 插件实现逐条实时捕获与 warn 规则即时提示
- 生成 AGENTS.md 建议行并对最弱提示词给出改写（Try instead）
- 本地仪表盘仅监听 127.0.0.1，每次运行使用新访问令牌

## 适用场景

- 回顾自己给 AI 编码代理的提示词，减少反复纠正
- 把团队总结出的提示规则沉淀进 AGENTS.md
- 在团队服务器上查看多开发者、多仓库的提示质量趋势

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: askright reads your local history from **Claude Code**, **GitHub Copilot CLI**, the **Grok Build** desktop app (form
> L9: Everything stays on your machine. askright never sends prompts anywhere. Prompts are stored inside the repo they bel

## 星数曲线

```mermaid
xychart-beta
    title "santoshyadavdev/askright 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 low · 依据 README sha `8efaf3f7ac36` · [字段定义](../../DATASET.md)*
