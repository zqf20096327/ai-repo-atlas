# devops-thiago/ThrillhouseBot

⭐ 41 · Java · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管 GitHub App：用 AI 审查 PR 并内联提交建议**

以 Quarkus 构建并分发为 GraalVM 原生二进制的 GitHub App，向 OpenAI 兼容 chat API 发送 diff 并生成审查结果：按严重度标注问题、一键应用内联建议、二次校验 finding 与 diff 一致性、跟踪历史 finding 的修复状态、每轮原地编辑汇总评论。支持 /review、/summary、/generate-tests 等评论命令与 @提及对话，diff 按 token 预算分批并行审查，附 Next.js 实时仪表盘与 OpenTelemetry/Prometheus 可观测性。模型能力取决于所配置的模型。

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

- 任意 OpenAI 兼容端点可用，DeepSeek 为默认 provider，支持 Ollama 本地模型
- 分批并行审查 + token 预算控制，第二轮校验 finding 与 diff 一致性
- 评论命令体系（/review /fix /remember 等）与写权限校验
- Next.js 实时仪表盘，OTLP/Prometheus 指标导出

## 适用场景

- 自托管替代托管服务的 PR 自动审查机器人
- 用本地 Ollama 模型审查私有仓库代码
- 跟踪团队成员对审查 finding 的修复与驳回情况
- 通过仪表盘统计审查成本与 token 消耗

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
    x-axis ["2026-11-29", "2026-12-03", "2026-12-05", "2026-12-23", "2026-12-28"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-29 38 → 2026-12-28 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3cd2d42c3b1a` · [字段定义](../../DATASET.md)*
