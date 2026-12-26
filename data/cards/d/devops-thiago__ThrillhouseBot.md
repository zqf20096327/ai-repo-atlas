# devops-thiago/ThrillhouseBot

⭐ 41 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/devops-thiago/ThrillhouseBot) · 个人维护

**自托管 GitHub App：AI 审查 PR 差异并给出内联建议**

以 Quarkus 构建并以 GraalVM 原生二进制分发的 GitHub App，向 OpenAI 兼容聊天 API 发送 PR 差异进行审查，产出带严重级别标签的发现与可一键应用的内联建议。机制包括大差异分批并行审查、二次核对发现与差异一致性、跟进审查追踪修复状态、评论命令（/review、/improve、/generate-tests 等）与 @ 提及对话。支持 DeepSeek、OpenRouter、Ollama 本地模型等任意 OpenAI 兼容端点，附带 Next.js 实时仪表盘与 OpenTelemetry 指标。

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

- 将 PR 差异分批并行审查并按 token 预算打包，列出超预算文件
- 二次核对发现与描述句是否与差异一致，跟进审查追踪修复/拒绝状态
- 兼容任意 OpenAI chat-completions 端点，含 Ollama 本地模型
- Next.js 实时仪表盘与 OpenTelemetry/Prometheus 指标导出

## 适用场景

- 为自托管仓库接入自动化 PR 代码审查
- 用本地 Ollama 模型在离线环境审查代码差异
- 按仓库约定配置审查规则并追踪发现的修复情况

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: ThrillhouseBot is a GitHub App that reviews pull requests. It is built with
> L33: - Reviews diffs for correctness, security, regressions, stale comments and code quality, and tags every finding `cr
> L53: ThrillhouseBot works with any endpoint that implements the OpenAI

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3242ddb5c86b` · [字段定义](../../DATASET.md)*
