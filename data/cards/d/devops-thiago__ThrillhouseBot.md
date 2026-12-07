# devops-thiago/ThrillhouseBot

⭐ 40 · Java · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管 GitHub App：用 LLM 审查 PR 并贴出内联建议**

以 Quarkus 构建并分发为 GraalVM 原生二进制的 GitHub App，读取 PR diff 送入 OpenAI 兼容 chat API（含 Ollama 本地模型）做代码审查，按 critical/high/medium/low 标注发现并贴内联可应用建议。机制包括大批量 diff 分批并行评审、二次校验发现与 diff 的一致性、跟进评审追踪历史发现状态、每 PR 一条就地更新的总结评论，以及 /review、/summary、/improve、/generate-tests、/fix 等评论命令。提供 Next.js 实时仪表盘与 OpenTelemetry/Prometheus 指标。命令消耗操作者的 AI 预算，除 /help 外需写权限。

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

- diff 分批并行评审与 token 预算控制，超限文件被列出
- 二次校验 pass 对照 diff 检查发现、建议修复与描述矛盾
- /fix 可自动开修复 PR（opt-in）；学习记忆 /remember、/forget
- OpenTelemetry 追踪、成本计数与 Prometheus /metrics 暴露

## 适用场景

- 给自托管仓库接入自动化 AI 代码审查
- 用本地 Ollama 模型在离线环境审查 PR
- 让机器人在 PR 中生成 changelog、doc comments 与单测建议

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L17: OpenAI-compatible chat API, including local models served by Ollama. The model
> L33: - Reviews diffs for correctness, security, regressions, stale comments and code quality, and tags every finding `cr

## 星数曲线

```mermaid
xychart-beta
    title "devops-thiago/ThrillhouseBot 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 35 --> 41
    line [36, 37, 38, 39, 40, 40]
```

2026-11-07 36 → 2026-12-07 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `91acbe82920b` · [字段定义](../../DATASET.md)*
