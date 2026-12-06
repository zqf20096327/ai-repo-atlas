# bluebear-io/baloo-bear

⭐ 39 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/bluebear-io/baloo-bear) · [官网](https://bluebear.io/projects/baloo-bear) · 组织维护

**自托管的 GitHub PR AI 代码审查 Agent，供开发团队使用**

以 GitHub App 形式部署的代码审查服务：读取 PR diff 与仓库上下文，基于 PI 运行 agent 探索代码文件，按严重级别（CRITICAL/HIGH/MEDIUM/LOW）路由审查结果，发出行内评论并可选自动批准。读取仓库 AGENTS.md/CONTRIBUTING.md 强制执行项目规范，支持按 PR 提供审查指引、讨论线程跟踪、第二次 LLM 校验以降低误报，以及可选的 PostgreSQL 审查历史面板。部署方式为 Docker Compose，模型凭证由使用方自行提供。不阻塞合并，人类决定是否通过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 审查：用 PI 读文件、grep、探索仓库，而非仅看 diff
- 多模型提供方：Anthropic、Amazon Bedrock、Google、OpenAI、Databricks AI Gateway
- 严重级别路由与第二次 LLM 误报校验（默认开启）
- 本地 dry-run 脚本可对本地 git diff 运行同一审查流水线

## 适用场景

- 团队自托管 AI 代码审查，代码不经过第三方托管后端
- 在人类审查前捕获安全漏洞、缺失错误处理与规范违规
- 对依赖更新 PR 使用 Dependabot 专用审查逻辑
- 开 PR 前在本地对工作区 diff 做预审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: Baloo is an open source **GitHub App for AI pull request review**. It installs on your repositories, reads PR diffs 
> L11: Baloo is built for teams that want a **self-hosted AI code review agent** instead of a hosted SaaS reviewer. You ru
> L63: |**FP reduction**|Second LLM pass (on by default) that verifies findings and drops false positives|

## 星数曲线

```mermaid
xychart-beta
    title "bluebear-io/baloo-bear 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-06 39 → 2026-12-06 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4e6e2cf5fecc` · [字段定义](../../DATASET.md)*
