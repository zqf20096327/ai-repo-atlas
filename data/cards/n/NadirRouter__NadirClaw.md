# NadirRouter/NadirClaw

⭐ 667 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/NadirRouter/NadirClaw) · [官网](https://getnadir.com) · 组织维护

**自托管 LLM 路由器：把简单提示分配给便宜/本地模型**

以 OpenAI 兼容代理形式运行的 LLM 路由器，按请求自动分级：先用约 10ms 的嵌入分类器预测能回答该提示的最小模型，再用规则启发式验证器评分回答质量，低于阈值 τ=0.80 时自动升级到更强模型。提供上下文压缩、回退链、成本追踪与终端仪表盘，密钥留在本机、路由直达各 provider。支持 Claude Code、Cursor、Codex 等客户端。采用 PolyForm Noncommercial 1.0.0 许可，商业使用需向官方购买商业许可。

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

- 路由-验证-升级三步级联：~10ms 分类器 + 启发式验证器 + τ=0.80 升级阈值
- OpenAI 兼容代理（/v1/chat/completions）与 Anthropic 兼容端点（/v1/messages）
- 上下文压缩、回退链、会话模型固定、成本追踪（savings CLI）
- 可插拔分类器（binary centroid / DistilBERT / Laya）与 N-tier YAML 配置热加载

## 适用场景

- 用 Claude Code/Cursor 时自动把简单请求路由到低成本模型
- 自托管网关集中管理多个 provider 的 API key 与预算
- 模型故障时通过回退链保持服务可用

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
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-29"]
    y-axis "stars" 659 --> 668
    line [661, 660, 661, 663, 665, 666, 667, 666, 667]
```

2026-10-27 661 → 2026-11-29 667（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c163d3310324` · [字段定义](../../DATASET.md)*
