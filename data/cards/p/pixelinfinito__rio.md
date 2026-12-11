# pixelinfinito/rio

⭐ 4 · JavaScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/pixelinfinito/rio) · [官网](https://getrio.dev) · 组织维护

**终端优先的开源 AI 代码审查 CLI 与 TUI**

Rio 在终端中运行分阶段代码审查流水线：默认本地执行确定性检查（类型检查、lint、变更行覆盖、密钥扫描、依赖审计、影响图），无需云账号或 API key；可选在用户自己的 Cloudflare 账户中部署后端，启用 AI 审查者、盲投票独立验证与 GitHub PR 自动评论。提供交互式 TUI、json/md/sarif 报告导出、CI 集成、审查轮次间的发现记忆与反馈抑制，以及可选的浏览器 QA 测试。当前以 pre-release 形式发布，面向需要在推送前审查本地变更并掌控审查基础设施的开发团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地确定性检查默认运行，无需云账号或 API key
- 可选部署至用户自己的 Cloudflare 账户，支持盲投票多 AI 审查者独立验证
- 每条发现带严重度与证据级别（reproduced/static_proven/plausible/refuted）
- 支持 json/md/sarif 报告导出与 CI 集成，并提供浏览器 QA 测试

## 适用场景

- 推送前在终端审查未提交或分支变更
- 在 CI 中导出 SARIF 报告并按策略失败构建
- 在自己的 Cloudflare 账户中运行 AI 审查并自动化 GitHub PR 评论
- 对用户旅程做多视口、明暗主题的浏览器 QA 测试

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: Rio: open-source AI code review, right in your terminal. Pipeline: prepare, checks and graph run on your machine; tr
> L5: **Rio is an open-source alternative to CodeRabbit and Greptile, with code review in your terminal and infrastructure
> L15: Rio runs a staged review pipeline. **Deterministic checks run locally on your machine**—no cloud account or API key

## 星数曲线

```mermaid
xychart-beta
    title "pixelinfinito/rio 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `ef80fd9e259e` · [字段定义](../../DATASET.md)*
