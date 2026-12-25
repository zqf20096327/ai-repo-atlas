# devops-thiago/ThrillhouseBot

⭐ 41 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管 GitHub App，用 AI 审查 PR 并发内联建议**

基于 Quarkus 并以 GraalVM 原生二进制分发的 GitHub App：读取 PR diff 发送到 OpenAI 兼容 chat API（含 Ollama 本地模型），输出带严重级别标注的发现、可一键应用的内联建议，并按 token 预算并行分批审查大 diff。提供二次校验、跟进审查、每轮就地更新的总结评论、评论命令（/review、/improve、/generate-tests 等十余个）与 WebSocket 活动看板。面向需要自托管代码审查机器人的开发团队；模型能力决定可审查的语言。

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

- 兼容任何 OpenAI chat-completions 端点，DeepSeek 为默认 provider，支持 Ollama 本地模型
- 大 diff 按 token 预算分批并行审查，超预算文件被列出
- 二轮校验发现与描述句，跟进审查追踪发现修复/驳回状态
- OpenTelemetry 追踪、成本计数与 Prometheus 指标导出

## 适用场景

- 在 GitHub 仓库自托管自动化 PR 审查机器人
- 用本地 Ollama 模型审查代码、控制数据去向
- 通过 /generate-tests、/improve 让 AI 为改动补测试与建议

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L16: Quarkus and distributed as a GraalVM native binary. It sends diffs to an
> L17: OpenAI-compatible chat API, including local models served by Ollama. The model

## 星数曲线

```mermaid
xychart-beta
    title "devops-thiago/ThrillhouseBot 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-05", "2026-12-23", "2026-12-25"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-26 38 → 2026-12-25 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a8e88ae3faa9` · [字段定义](../../DATASET.md)*
