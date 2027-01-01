# voidmind-io/voidllm

⭐ 154 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**自托管 LLM 代理与 AI 网关：团队统一接入且不存任何提示词**

部署在应用与模型提供商之间的自托管代理/网关，以单个 Go 二进制分发。应用通过 OpenAI 兼容 API 调用，网关完成密钥鉴权、org/team/user 层级 RBAC、速率与 token/成本预算、模型别名路由、多部署负载均衡与故障转移；仅记录元数据（谁调用、哪个模型、token 数、延迟），提示词与响应内容不落盘。另提供 PII 伪名化过滤器（beta）与 MCP 网关（含 WASM 沙箱内的 Code Mode）。限制：不支持 MCP SSE 传输；需要提示词日志的 hosted SaaS 场景明确不适用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零知识架构：不存储/记录任何提示词与响应内容，仅记录元数据
- 虚拟密钥 + org/team/user/key 层级 RBAC 与速率、token/成本预算
- 模型别名路由、4 策略负载均衡、自动故障转移与熔断
- 内置 PII 伪名化过滤器（beta）与 MCP 网关 + Code Mode

## 适用场景

- 给团队分发 LLM 访问而不外发提供商 API key
- 切换或备份模型提供商时不改动各应用代码
- 按 key/团队/组织追踪用量并控制预算
- 对发送给提供商的内容做 PII 伪名化处理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: VoidLLM is a self-hosted LLM proxy and AI gateway between your applications and your providers: OpenAI, Anthropic, A
> L31: > **Privacy-First by Design:** VoidLLM is a zero-knowledge LLM proxy - it never stores, logs, or persists any promp
> L106: |Routing|Model aliases, load balancing (4 strategies), failover, circuit breakers|

## 星数曲线

```mermaid
xychart-beta
    title "voidmind-io/voidllm 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 147 --> 155
    line [149, 148, 149, 150, 151, 152, 153, 154, 154]
```

2026-12-03 149 → 2027-01-01 154（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9623bd0729eb` · [字段定义](../../DATASET.md)*
