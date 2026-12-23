# NadirRouter/NadirClaw

⭐ 665 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/NadirRouter/NadirClaw) · [官网](https://getnadir.com) · 组织维护

**自托管 LLM 路由器：简单提示走便宜模型，按需升级**

以 OpenAI 兼容代理形式运行的本地 LLM 路由器，核心机制为三步级联：约 10ms 嵌入分类器预测最小可用模型、规则启发式验证器对回答打分、低于阈值 τ=0.80 时自动升级到更强模型。支持三层路由、YAML 级联规则、上下文压缩、fallback 链与会话粘滞，附成本追踪 CLI。面向使用 Claude Code、Codex 等编码工具的个人开发者；采用 PolyForm Noncommercial 许可，商用需向官方购买授权。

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

- Route-Verify-Escalate 级联：便宜模型先行，验证不过自动升级
- OpenAI 兼容 drop-in 代理，兼容 Claude Code/Cursor/Codex 等客户端
- 可插拔分类器（binary centroid/DistilBERT/Laya）与 N 层 YAML 配置热重载
- 上下文压缩、fallback 链、成本追踪与预算告警

## 适用场景

- 编码会话中把简单提示路由到便宜或本地模型省钱
- 为 Claude Code/Codex 配置统一的本地代理入口
- 需要模型故障时自动 fallback 到备选链

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  NadirClaw routes every prompt to the cheapest model that can reliably answer, verifies the
> L12:  NadirClaw is the source-available, self-hosted core of Nadir (getnadir.com), the hosted LLM router built by the sa
> L39: - **Drop-in proxy** — works with any OpenAI-compatible tool

## 星数曲线

```mermaid
xychart-beta
    title "NadirRouter/NadirClaw 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-21", "2026-12-23"]
    y-axis "stars" 663 --> 668
    line [666, 667, 666, 665, 664, 665, 665]
```

2026-11-24 666 → 2026-12-23 665（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `cd05d34b5922` · [字段定义](../../DATASET.md)*
