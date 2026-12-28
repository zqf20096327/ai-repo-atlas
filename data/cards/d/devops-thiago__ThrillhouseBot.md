# devops-thiago/ThrillhouseBot

⭐ 41 · Java · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管的 GitHub PR 审查机器人，用 AI 审查 diff 并发布行内建议**

以 GitHub App 形式运行的拉取请求审查机器人，基于 Quarkus 构建并以 GraalVM 原生二进制分发。将 diff 发送到任意 OpenAI 兼容的 chat-completions 接口（含本地 Ollama），按 critical/high/medium/low 标注发现项，支持一键应用的行内建议、第二轮核对、批量并行审查、评论命令（/review、/summary、/fix、/generate-tests 等）及跟进追踪修复状态。附带 Next.js 实时仪表盘（WebSocket 活动流、成本与 token 追踪）和 OpenTelemetry/Prometheus 可观测性。面向需要自托管代码审查流程的仓库维护者。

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

- 支持任意 OpenAI 兼容端点，含本地 Ollama，逐仓库配置指令与忽略规则
- 大 diff 按 token 预算分批并行审查，二轮核对发现项与描述句
- 14 个评论命令：审查、总结、生成测试、草拟修复 PR、记忆仓库约定等
- Next.js 实时仪表盘与 OpenTelemetry/Prometheus 指标导出

## 适用场景

- 用评论命令生成 CHANGELOG、文档注释和单元测试草稿

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f9398b0b92f6` · [字段定义](../../DATASET.md)*
