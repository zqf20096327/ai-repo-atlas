# aeonfun/diel-cloud-aeon

⭐ 14 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aeonfun/diel-cloud-aeon) · [官网](https://t.me/aeon_agent) · 组织维护

**在 GitHub Actions 上 24/7 定时运行技能的自主 agent 框架**

以 GitHub 仓库 + Actions 为载体的 agent 运行框架：技能为 SKILL.md 单文件（frontmatter + 提示词），经 run-harness 契约分发到 10 种 agent CLI 执行，按 cron 调度无人值守运行，含跨运行记忆、按条件触发、自检修复失败技能（heartbeat→skill-repair 循环）与 fleet 实例分裂。六个技能包共 99 个技能，覆盖代码提交、部署到 Vercel、漏洞披露与内容生产。浏览器仪表盘或 Node.js 终端初始化，运行发生在用户自己的 GitHub Actions 上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能为单个 SKILL.md 文件，同一文件经 run-harness 在 10 种 agent CLI 上运行
- GitHub Actions cron 定时无人值守运行，记忆与密钥存于用户自己的仓库
- 自修复循环：模型对每次运行 1-5 评分，检测并修复失效技能
- spawn-instance 将单实例分裂为隔离计费与密钥的专用实例集群

## 适用场景

- 定时让 agent 向我的仓库提交 PR、扫描并私下披露漏洞
- 定时聚合加密市场或社交信息并生成日报
- 在 ChatGPT/Claude 中通过 MCP 连接器查看和触发我的技能

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L86: ## Support ten harnesses: Claude, Grok, Codex, Pi, Vibe, Kimi, fx, Cursor, Hermes, Droid
> L88:  Ten engines, one socket - a SKILL.md flows through run-harness into any of ten agent CLIs: Claude, Grok, Codex, Pi
> L24:  Quick start in four steps: Sign in, Connect, Pick, Run. 1 Sign in - log in with GitHub at www.aeon.fun/connect and

## 星数曲线

```mermaid
xychart-beta
    title "aeonfun/diel-cloud-aeon 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-16 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `77d835401549` · [字段定义](../../DATASET.md)*
