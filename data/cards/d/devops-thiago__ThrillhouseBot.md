# devops-thiago/ThrillhouseBot

⭐ 41 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管 GitHub App：用本地或云端 LLM 审查 PR 并给行内建议**

以 Quarkus 构建并分发为 GraalVM 原生二进制的 GitHub App，将 PR diff 发送到任意 OpenAI 兼容 chat API（含本地 Ollama）进行审查。审查发现按严重度打标并附可一键应用的行内建议；对大 diff 按 token 预算分批并行审查，二道校验复核发现是否与 diff 相符；支持评论命令（/review、/improve、/generate-tests 等）、每轮就地更新的汇总评论、后续审查跟踪发现处置状态、可选凭据泄漏确定性扫描，以及带 WebSocket 活动流与成本图表的 Next.js 仪表盘，并可经 OTLP 导出 OpenTelemetry 指标。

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

- 支持任意 OpenAI 兼容端点，包括本地 Ollama，模型可配置
- 大 diff 按 token 预算分批并行审查，二道校验复核发现与 diff 一致性
- 评论命令驱动：/review、/improve、/generate-tests、/fix、/remember 等，且校验命令发起者权限
- Next.js 实时仪表盘与 OpenTelemetry 指标导出（OTLP/Prometheus）

## 适用场景

- 在自托管环境用本地模型审查团队的 pull request
- 按严重度分级获取 PR 的安全与回归问题及行内修复建议
- 用命令自动生成 PR 描述、CHANGELOG 草稿和单元测试
- 跟踪历史发现是否被修复或被维护者合理拒绝

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L17: OpenAI-compatible chat API, including local models served by Ollama. The model
> L33: - Reviews diffs for correctness, security, regressions, stale comments and code quality, and tags every finding `cr

## 星数曲线

```mermaid
xychart-beta
    title "devops-thiago/ThrillhouseBot 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-23", "2026-12-26"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-27 38 → 2026-12-26 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ae59fceb88b6` · [字段定义](../../DATASET.md)*
