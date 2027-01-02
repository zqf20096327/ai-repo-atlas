# devops-thiago/ThrillhouseBot

⭐ 42 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管 GitHub App：用本地或云端模型审查 PR 并给出行内建议**

以 Quarkus 构建并分发为 GraalVM 原生二进制的 GitHub App，向任何 OpenAI 兼容 chat API（含 Ollama 本地模型）发送 diff，生成按 critical/high/medium/low 分级的审查发现、可一键应用的行内建议，并通过 WebSocket 活动流、成本图表与 token 统计的 Next.js 仪表盘实时展示。审查按 token 预算分批并行执行，第二轮检查对照 diff 校验发现与摘要；支持评论命令（/review、/fix、/generate-tests 等）、仓库级配置文件与 learnings 记忆。提供 OpenTelemetry 追踪与 Prometheus 指标。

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

- diff 审查发现按严重度分级，行内建议一键应用
- 分批并行审查并设 token 预算，超限文件明确列出
- 支持任意 OpenAI 兼容端点，含 Ollama 本地模型
- 可选无模型调用的凭证泄露与 IaC 配置确定性扫描

## 适用场景

- 自托管替代托管服务为团队仓库做自动 PR 审查
- 用本地 Ollama 模型在不外发代码的前提下审查 diff
- 跟踪审查成本、token 用量与延迟指标
- 用 /fix、/generate-tests 等命令在 PR 内生成补丁与测试

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L53: ThrillhouseBot works with any endpoint that implements the OpenAI
> L33: - Reviews diffs for correctness, security, regressions, stale comments and code quality, and tags every finding `cr

## 星数曲线

```mermaid
xychart-beta
    title "devops-thiago/ThrillhouseBot 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-12-04 39 → 2027-01-02 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `78eb798c00b6` · [字段定义](../../DATASET.md)*
