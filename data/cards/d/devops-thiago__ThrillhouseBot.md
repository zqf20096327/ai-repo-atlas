# devops-thiago/ThrillhouseBot

⭐ 41 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**GitHub App 形式的 AI PR 审查机器人，自托管可接本地模型**

以 Quarkus 构建并以 GraalVM 原生二进制分发的 GitHub App：把 PR diff 发送到 OpenAI 兼容的 chat API（含 Ollama 本地模型），按 critical/high/medium/low 分级输出发现，生成可一键应用的内联建议；支持大 diff 分批并行审查、第二遍复核发现与描述矛盾句、跟进审查追踪早期发现的修复状态、每 PR 一条持续更新的总结评论，以及 /review、/summary、/improve、/generate-tests、/fix 等评论命令；带 Next.js 实时仪表盘与 OpenTelemetry/Prometheus 指标，支持自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发送 diff 到任意 OpenAI 兼容端点，包括 Ollama 本地模型
- 大 diff 分批并行审查，受 token 预算与最大调用数约束
- 第二遍复核发现与描述矛盾句，跟进审查追踪修复状态
- 评论命令：/review、/improve、/generate-tests、/fix（默认关闭）等

## 适用场景

- 给仓库配置自动 PR 审查并按标签/作者/分支控制触发
- 用本地 Ollama 模型在自托管环境下审查代码
- 通过 /fix 与 /generate-tests 让机器人生成修复分支与单元测试

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L17: OpenAI-compatible chat API, including local models served by Ollama. The model
> L33: - Reviews diffs for correctness, security, regressions, stale comments and code quality, and tags every finding `cr

## 星数曲线

```mermaid
xychart-beta
    title "devops-thiago/ThrillhouseBot 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-05", "2026-12-23", "2026-12-24"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-25 38 → 2026-12-24 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c8b707d248d2` · [字段定义](../../DATASET.md)*
