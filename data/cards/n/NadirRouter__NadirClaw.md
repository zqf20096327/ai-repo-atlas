# NadirRouter/NadirClaw

⭐ 666 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/NadirRouter/NadirClaw) · [官网](https://getnadir.com) · 组织维护

**自托管 LLM 路由器：按提示复杂度分流到廉价/昂贵模型**

以 OpenAI 兼容代理形式运行的 LLM 路由器，面向使用 Claude Code、Cursor、Codex 等编码工具的开发者。机制为三步级联：约 10ms 嵌入分类器预测最小可用模型并先行路由，规则启发式验证器对回答评分（拒绝/截断/JSON 失败），低于阈值 τ=0.80 时自动升级到更强模型。支持 N 层 YAML 配置、fallback 链、会话内模型固定、上下文压缩与费用追踪 CLI。以 pip 安装，本地运行，API key 不出本机；许可为 PolyForm Noncommercial 1.0.0（非商业免费，商业需另行授权）。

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

- Route→Verify→Escalate 三步级联：廉价模型先行，验证不过自动升级
- 兼容 OpenAI 协议的 drop-in 代理，适配 Claude Code/Cursor/Codex 等客户端
- 可插拔分类器（binary centroid / DistilBERT / Laya）与 N 层 YAML 路由配置热加载
- 上下文压缩、fallback 链与 savings CLI 费用追踪

## 适用场景

- 让编码代理（Claude Code/Codex）的简单提示走便宜模型以降低 API 支出
- 为 AI API 调用做逐请求费用测量与预算告警
- 在模型宕机时自动切换 fallback 模型链保证可用
- 自托管部署，不经第三方代理直接连各家 provider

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
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 663 --> 668
    line [666, 667, 666, 665, 664, 665, 666, 666]
```

2026-11-26 666 → 2026-12-25 666（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f9bbfd0af4de` · [字段定义](../../DATASET.md)*
