# devops-thiago/ThrillhouseBot

⭐ 40 · Java · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管 GitHub App：用 AI 审查 PR 差异并在线贴建议**

以 Quarkus 构建并以 GraalVM 原生二进制分发的 GitHub App，读取 PR 差异发送到 OpenAI 兼容聊天 API 进行审查，按 critical/high/medium/low 标记发现，生成可一键应用的内联建议；大差异按 token 预算分批并行审查，第二轮复核发现与描述句；支持 /review、/summary、/generate-tests 等 14 个评论命令，按仓库记忆约定，配 Next.js 实时仪表盘与 OpenTelemetry 指标导出。面向自托管维护者，模型由所配置的 API 决定可审查的语言。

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

- 差异审查与分级标记，内联建议一键应用
- token 预算内分批并行审查，第二轮复核发现
- 14 个评论命令与 @thrillhousebot 对话式回复
- Next.js 实时仪表盘与 OTLP/Prometheus 指标导出

## 适用场景

- 给自托管仓库自动审查每个 PR 并追踪发现是否被修复
- 用 /generate-tests 与 /add-docs 为变更代码补测试与文档注释
- 通过仪表盘跟踪审查次数、成本与 token 用量

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L16: Quarkus and distributed as a GraalVM native binary. It sends diffs to an
> L33: - Reviews diffs for correctness, security, regressions, stale comments and code quality, and tags every finding `cr

## 星数曲线

```mermaid
xychart-beta
    title "devops-thiago/ThrillhouseBot 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-12-03", "2026-12-05", "2026-12-09"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-11-10 37 → 2026-12-09 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3bc572bcf394` · [字段定义](../../DATASET.md)*
