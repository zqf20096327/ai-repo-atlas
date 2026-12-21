# devops-thiago/ThrillhouseBot

⭐ 40 · Java · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管 GitHub App：用 AI 审查 PR 并发内联建议**

基于 Quarkus 并以 GraalVM 原生二进制分发的 GitHub App，将 PR diff 发送到 OpenAI 兼容的 chat API（含 Ollama 本地模型），产出正确性、安全、回归等维度的审查发现并分级标注，支持一键应用的内联建议、二次核对、跟进复审、评论命令（/review、/improve、/generate-tests 等）与仓库级学习记忆。提供 Next.js 实时仪表盘、OpenTelemetry 指标与成本统计；通过环境变量配置 provider，审查语言取决于所配置的模型。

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

- 支持任意 OpenAI 兼容端点，含 Ollama 本地模型，DeepSeek 为默认 provider
- 大 diff 按令牌预算分批并行审查，超预算文件单独列出
- 二次核对发现与建议、跟进复审追踪发现是否修复
- 评论命令集（/review、/summary、/improve、/generate-tests、/fix 等）与可选的凭据泄漏确定性扫描

## 适用场景

- 给自托管仓库接入自动 PR 代码审查
- 用本地 Ollama 模型在无云端 API 的情况下审查代码
- 通过评论命令生成 PR 描述、变更日志与单元测试建议

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L17: OpenAI-compatible chat API, including local models served by Ollama. The model
> L33: - Reviews diffs for correctness, security, regressions, stale comments and code quality, and tags every finding `cr

## 星数曲线

```mermaid
xychart-beta
    title "devops-thiago/ThrillhouseBot 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-05", "2026-12-21"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-22 38 → 2026-12-21 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `82a7dabae76c` · [字段定义](../../DATASET.md)*
