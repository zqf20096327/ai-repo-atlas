# aulite-ai/aulite

⭐ 254 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/aulite-ai/aulite) · 个人维护

**自托管 LLM 代理：审计日志+EU AI Act/GDPR 风险筛查**

部署在应用与 AI 服务商之间的 HTTP 代理，应用仅需修改 base URL。对每个请求与响应做关键词规则筛查（146 条规则覆盖 Annex III 全部 8 类高风险领域、11 种欧洲个人数据格式模式），并写入 SHA-256 哈希链的防篡改审计日志（SQLite），可经 /verify 端点验证完整性。生成按条款组织的 PDF 报告（Art. 12/27/72/73），带仪表盘展示风险趋势与被标记请求。可选 LLM Judge 做语义分析；支持 SSE 流式。README 声明其为工具而非法律意见，使用不等于合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SHA-256 哈希链防篡改审计日志，/verify 端点随时验证
- 146 条关键词规则覆盖 EU AI Act Annex III 全部 8 类领域，确定性检查开销 <5ms
- 生成 Art. 12/27/72/73 对应的 PDF 合规报告草稿
- 支持 OpenAI/Anthropic/Azure OpenAI 及任意 OpenAI 兼容 API，按模型名自动路由

## 适用场景

- 为受 EU AI Act 约束的高风险 AI 系统留存可验证的操作日志
- 雇佣/信贷/保险等场景筛查请求中的合规风险措辞
- 审计时向检查方出示可自行验证完整性的日志

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: Aulite is a transparent HTTP proxy that sits between your application and any AI provider. It screens every request
> L116: **Provider Support**
> L143: Self-hosted. Single Docker container. The audit log stays on your infrastructure. Requests go to the AI provider y

## 星数曲线

```mermaid
xychart-beta
    title "aulite-ai/aulite 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 249 --> 255
    line [250, 254]
```

2026-12-30 250 → 2026-12-31 254（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7f44954a55e3` · [字段定义](../../DATASET.md)*
