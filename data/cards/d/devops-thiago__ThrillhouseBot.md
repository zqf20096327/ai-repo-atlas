# devops-thiago/ThrillhouseBot

⭐ 40 · Java · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**AI 审查 GitHub PR 的 Quarkus GitHub App，行内建议与仪表盘**

以 GitHub App 形式部署的 PR 审查机器人：将 diff 发送到 OpenAI 兼容的 chat API，按正确性、安全、回归等维度产出分级发现，发布可一键应用的行内建议，并对发现做第二遍核验。支持 13 种斜杠命令（审查、摘要、生成测试、变更日志等）与 @ 提及对话，提供批次并行、token 预算控制、follow-up 复查与仓库级记忆。以 GraalVM 原生二进制分发，附带 Next.js 实时仪表盘与 OpenTelemetry/Prometheus 指标。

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

- diff 审查并发布可一键应用的行内建议，发现按 critical/high/medium/low 分级
- 13 种斜杠命令与 @thrillhousebot 对话交互，支持 /remember 仓库级约定记忆
- 任何 OpenAI 兼容端点均可接入，DeepSeek 为默认 provider，支持 Ollama 本地模型
- Next.js 实时仪表盘与 OTLP/Prometheus 可观测性导出

## 适用场景

- 给团队仓库自动审查每个 PR 并给出行内修复建议
- 用本地 Ollama 模型自托管跑代码审查
- 跟踪早期审查发现是否已在后续提交中修复
- 统计各模型审查成本与 token 消耗

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L16: Quarkus and distributed as a GraalVM native binary. It sends diffs to an
> L33: - Reviews diffs for correctness, security, regressions, stale comments and code quality, and tags every finding `cr

## 星数曲线

```mermaid
xychart-beta
    title "devops-thiago/ThrillhouseBot 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-05", "2026-12-19"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-20 38 → 2026-12-19 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7f7de0ca388c` · [字段定义](../../DATASET.md)*
