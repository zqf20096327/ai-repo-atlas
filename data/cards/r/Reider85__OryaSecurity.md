# Reider85/OryaSecurity

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Reider85/OryaSecurity) · [官网](https://reider85.github.io/OryaSecurity/) · 个人维护

**LLM 流量的内联安全代理：拦截 PII、密钥与提示注入**

部署在 AI 应用与 LLM 提供方之间的自托管安全代理，双向扫描：入站提示检测 PII、密钥与提示注入（regex + DeBERTa-v3 分类器 + 对 10K 已知攻击的向量检索），出站生成内容检测泄露，返回 allow/block 判定并为安全运维写入审计日志。支持 SSE 流式逐块扫描与熔断降级，策略经 OPA/Rego 管理，PII 可经 Vault 令牌化并还原。技术栈 FastAPI/PostgreSQL/Redis，Docker Compose 启动，附 Web 仪表盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双向扫描：入站 PII/密钥/提示注入检测，出站泄露检测
- 29 条可热重载的 YAML 规则，OWASP LLM Top 10 映射
- SSE 流式逐块检查，违规即终止流
- OpenAI 客户端可直接指向代理，无需改动代码

## 适用场景

- 给已上线的 LLM 应用加一道防止 PII 与密钥外泄的代理层
- 安全团队集中审计 AI 流量中的提示注入攻击
- 按租户管理 LLM 防护策略与规则版本

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **LLM Security Scanner** — an inline security proxy between your AI app and any
> L6: OpenAI-compatible LLM provider. Inspects prompts **and** generations in both directions,
> L64: |📜|**Policy-as-code** — OPA + Rego, OWASP LLM Top 10 mapping, versioned cosign-signed bundles, per-tenant presets|

## 星数曲线

```mermaid
xychart-beta
    title "Reider85/OryaSecurity 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 20
    line [12, 18, 19, 19]
```

2026-12-23 12 → 2027-01-01 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `48562a2257e3` · [字段定义](../../DATASET.md)*
