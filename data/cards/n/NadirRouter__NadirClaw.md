# NadirRouter/NadirClaw

⭐ 664 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/NadirRouter/NadirClaw) · [官网](https://getnadir.com) · 组织维护

**自托管 LLM 路由器：简单提示走便宜模型以降低成本**

本地运行的 OpenAI 兼容代理，把每个提示先路由到能可靠回答的最便宜模型，用规则启发式验证器对回答打分，低于阈值（τ=0.80）时自动升级到更强模型，并按基线记录每次请求的节省额。功能含三级路由、N 级 YAML 配置、回退链、上下文压缩、成本跟踪与流式支持。以 pip 包提供，PolyForm Noncommercial 1.0.0 许可，商用途径为同团队的托管版 Nadir。面向希望降低 API 成本的个人开发者与自托管用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Route-Verify-Escalate 三步级联：~10ms 嵌入分类器选最小可用模型，验证不达标自动升级
- OpenAI 兼容 drop-in 代理，兼容 Claude Code/Cursor/Codex 等客户端
- 可插拔分类器（centroid/DistilBERT/Laya）与声明式 YAML 级联规则热加载
- 上下文压缩、回退链、模型别名、会话持久化与成本节省 CLI

## 适用场景

- 在 Claude Code/Cursor 等编码工具前接入代理，把简单提示分流到便宜模型以降低 API 开销
- 自托管部署，API key 不离开本机，直接路由到各提供商
- 为多模型配置设置简单/中间/复杂三级与回退链
- 通过 savings CLI 跟踪路由节省额与预算告警

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12:  NadirClaw is the source-available, self-hosted core of Nadir (getnadir.com), the hosted LLM router built by the sa
> L44: > **Your keys. Your models. No middleman.** NadirClaw runs locally and routes directly to providers. No third-party
> L52: 1. **Route** — a ~10ms embedding classifier predicts the *smallest* model likely to answer and sends the prompt the

## 星数曲线

```mermaid
xychart-beta
    title "NadirRouter/NadirClaw 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 663 --> 668
    line [665, 666, 667, 666, 667, 666, 665, 664, 664]
```

2026-11-13 665 → 2026-12-12 664（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `7041df9849b2` · [字段定义](../../DATASET.md)*
