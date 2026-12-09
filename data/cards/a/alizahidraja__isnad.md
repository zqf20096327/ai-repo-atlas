# alizahidraja/isnad

⭐ 55 · Python · Apache-2.0 · 推送 2026-10-27 · [GitHub](https://github.com/alizahidraja/isnad) · [官网](http://isnadhq.com) · 个人维护

**为 LLM 管线中的声明传输链评级溯源的审计库**

ISNAD 记录一条声明在 AI 管线中经过的传输者链（scraper、模型、工具），对每个传输者在注册表中按完整性与精度评级，以最弱环节定链级，并通过决策矩阵决定 serve/review/quarantine，导出可签名验证的审计记录（SHA-256 自哈希、HMAC/Ed25519 签名、哈希链与 Merkle 日志）。以 Python 包提供，另有 JS/TS 验证器与 CLI。提供 LangChain/LangGraph、CrewAI、LlamaIndex、OpenTelemetry、MCP 集成。评级为操作者指定的先验加证据传播，不自动测量真实信任。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按最弱环节对声明传输链评级，导出可签名验证的审计记录
- 双日志（哈希链与 Merkle 批日志）检测修改、中间删除与重排
- 集成 LangChain/LangGraph、CrewAI、LlamaIndex、OpenTelemetry、MCP
- 评级为序数制（ṣaḥīḥ…mawḍūʿ），服务索引为内存单节点

## 适用场景

- 为 RAG/agent 管线的每条声明提供链路评级与审计证据
- 拦截来自不达标传输者的声明并路由人工审核
- 导出带签名的溯源记录用于合规佐证材料

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: ISNAD grades who handled a claim in an AI pipeline (the transmitters and the chain) and can export each verdict as a
> L45: A claim passes through a chain of transmitters — a scraper, a model, a tool. ISNAD:
> L141: ## Integrations

## 星数曲线

```mermaid
xychart-beta
    title "alizahidraja/isnad 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-20", "2026-11-22", "2026-11-23", "2026-12-06", "2026-12-09"]
    y-axis "stars" 52 --> 56
    line [53, 54, 53, 54, 55, 55]
```

2026-11-10 53 → 2026-12-09 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e237a5c63917` · [字段定义](../../DATASET.md)*
