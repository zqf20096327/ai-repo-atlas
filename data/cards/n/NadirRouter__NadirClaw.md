# NadirRouter/NadirClaw

⭐ 667 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/NadirRouter/NadirClaw) · [官网](https://getnadir.com) · 组织维护

**自托管 LLM 路由器：把简单提示路由到廉价/本地模型降本**

以 OpenAI/Anthropic 兼容代理形式运行的 LLM 路由器，自托管部署，API key 不出本机。核心机制为三步级联：约 10ms 嵌入分类器预测最小可行模型、规则启发式验证器给回答打分（拒绝/截断/JSON 格式检查）、低于阈值 τ=0.80 时自动升级到更强模型；另有上下文压缩、回退链、会话模型固定、N 层 YAML 路由配置与成本追踪 CLI。许可证为 PolyForm Noncommercial 1.0.0（source-available），商业使用需向官方购买许可；托管版 Nadir Pro 提供训练版分类器与仪表盘。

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

- 路由-验证-升级三步级联，启发式验证器阈值 τ=0.80
- OpenAI/Anthropic 兼容 API，适配 Claude Code、Codex、Cursor 等客户端
- 可插拔分类器（centroid/DistilBERT/Laya）与 N 层 YAML 配置热重载
- 上下文压缩、回退链、成本追踪（nadirclaw savings CLI）

## 适用场景

- 给 Claude Code/Cursor 等编码工具做代理，压低 API 账单
- 本地自托管路由，不经过第三方中转
- 按请求自动在廉价模型与高端模型间分层

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  NadirClaw routes every prompt to the cheapest model that can reliably answer, verifies the
> L39: - **Drop-in proxy** — works with any OpenAI-compatible tool
> L182: - **OpenAI-compatible API** — drop-in replacement for any tool that speaks the OpenAI chat completions API (`/v1/c

## 星数曲线

```mermaid
xychart-beta
    title "NadirRouter/NadirClaw 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-29", "2026-12-01"]
    y-axis "stars" 659 --> 668
    line [660, 661, 663, 665, 666, 667, 666, 667, 667]
```

2026-10-29 660 → 2026-12-01 667（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8640dba7cfbf` · [字段定义](../../DATASET.md)*
