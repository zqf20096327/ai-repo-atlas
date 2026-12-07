# NadirRouter/NadirClaw

⭐ 665 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/NadirRouter/NadirClaw) · [官网](https://getnadir.com) · 组织维护

**自托管 LLM 路由器：将简单提示路由到低价模型以降低 API 成本**

以 OpenAI/Anthropic 兼容代理形式运行的 LLM 路由器：每次请求先由约 10ms 的嵌入分类器预测能回答该提示的最小模型，便宜模型的回答经规则启发式校验器（拒答/截断/JSON 格式失败）打分，低于 τ=0.80 阈值时自动升级到更强模型，并对每条请求对照基线计价。支持三级/N 级 YAML 路由配置、声明式级联规则热重载、agentic/推理/视觉请求检测、上下文压缩与回退链。通过 pip 安装，本地运行，API key 不离开本机；采用 PolyForm Noncommercial 许可，商用需向官方获取许可。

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

- 分类-校验-升级三段式路由，每请求约 10ms 分类开销
- OpenAI 与 Anthropic 兼容端点，适配 Claude Code/Cursor 等 OpenAI 兼容客户端
- 可插拔分类器与 N 级 YAML 配置，规则热重载
- 内置成本跟踪（savings CLI）、预算告警与回退链

## 适用场景

- 在编码会话中把简单提示交给低价模型降低 API 开销
- 为 Claude Code/Codex 等工具提供本地 drop-in 代理
- 需要模型故障时自动回退链保证可用性
- 跟踪并报告每个请求相对基线的节省金额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  NadirClaw routes every prompt to the cheapest model that can reliably answer, verifies the
> L39: - **Drop-in proxy** — works with any OpenAI-compatible tool
> L182: - **OpenAI-compatible API** — drop-in replacement for any tool that speaks the OpenAI chat completions API (`/v1/c

## 星数曲线

```mermaid
xychart-beta
    title "NadirRouter/NadirClaw 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 660 --> 668
    line [661, 663, 665, 666, 667, 666, 667, 666, 665, 665]
```

2026-11-07 661 → 2026-12-07 665（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `4d5c3c28d9c9` · [字段定义](../../DATASET.md)*
