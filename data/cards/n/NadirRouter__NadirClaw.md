# NadirRouter/NadirClaw

⭐ 668 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/NadirRouter/NadirClaw) · [官网](https://getnadir.com) · 组织维护

**自托管 LLM 路由器：简单提示走低价模型以降低成本**

以 OpenAI 兼容代理形式运行的本地 LLM 路由器，面向使用 Claude Code、Codex、Cursor 等工具的开发者。核心机制为三步级联：约 10ms 嵌入分类器预测能回答该提示的最小模型，规则启发式验证器对廉价模型输出打分（拒绝/截断/JSON 失败检查），低于阈值 τ=0.80 时自动升级到更强模型。附带成本追踪、fallback 链、上下文压缩与流式支持。采用 PolyForm Noncommercial 1.0.0 许可，为 source-available 而非开源；同团队提供托管版 Nadir（按请求计费）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 路由→验证→升级三步级联，仅在小模型不足时调用大模型
- OpenAI 兼容 drop-in 代理，兼容 Claude Code/Cursor/Codex 等客户端
- 可插拔分类器（centroid/DistilBERT/Laya）与 N-tier YAML 配置热加载
- 本地运行，API key 不离开本机，带 fallback 链与成本追踪

## 适用场景

- 给编码 agent 接一个代理，让简单提示自动路由到便宜模型
- 团队想降低 LLM API 开销并按请求统计节省金额
- 模型故障时通过 fallback 链保证服务不中断

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  NadirClaw routes every prompt to the cheapest model that can reliably answer, verifies the
> L39: - **Drop-in proxy** — works with any OpenAI-compatible tool
> L52: 1. **Route** — a ~10ms embedding classifier predicts the *smallest* model likely to answer and sends the prompt the

## 星数曲线

```mermaid
xychart-beta
    title "NadirRouter/NadirClaw 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 663 --> 669
    line [666, 665, 664, 665, 666, 667, 668, 668]
```

2026-12-04 666 → 2027-01-02 668（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ffd4d6034e99` · [字段定义](../../DATASET.md)*
