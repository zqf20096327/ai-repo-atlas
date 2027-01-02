# voidmind-io/voidllm

⭐ 154 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**给团队自托管的 LLM 网关：不存提示词、可管密钥与用量**

以 Go 单二进制形式提供的自托管 LLM 代理与 AI 网关，架设在应用与各服务商之间：应用以 OpenAI 兼容 API 调用，代理完成密钥认证、RBAC、限流与预算控制、模型别名解析、负载均衡与故障转移，仅记录元数据（调用者、模型、token 数、延迟），提示词与响应内容按架构设计不落盘。内置 PII 过滤（规则加自托管名称检测模型）、MCP 网关与 WASM 沙箱化的 Code Mode。社区版免费含核心功能，另有 Pro/Enterprise/Enterprise Plus 付费层级，许可证为 Apache 2.0 + Enterprise。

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

- 零知识代理架构：提示词与响应内容不写入磁盘，仅记录元数据
- org/team/user/key 四级访问控制，每键/团队/组织的用量与成本追踪
- 多部署负载均衡、故障转移与熔断，客户端经模型别名路由
- MCP 网关：外部 MCP 服务器代理、访问控制与 QuickJS WASM 沙箱 Code Mode

## 适用场景

- 企业内部向团队分发 LLM 访问而不外发服务商 API 密钥
- 按组织、团队、键追踪用量并执行 token/成本预算
- 为发往服务商的请求做 PII 假名化以支持 GDPR 合规
- 为编码 agent（Claude Code、Codex CLI）转发原生 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: VoidLLM is a self-hosted LLM proxy and AI gateway between your applications and your providers: OpenAI, Anthropic, A
> L31: > **Privacy-First by Design:** VoidLLM is a zero-knowledge LLM proxy - it never stores, logs, or persists any promp
> L44: Your apps speak the OpenAI API to VoidLLM. It authenticates the key, applies RBAC, rate limits and budgets, resolve

## 星数曲线

```mermaid
xychart-beta
    title "voidmind-io/voidllm 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 147 --> 155
    line [149, 148, 149, 150, 151, 152, 153, 154, 154]
```

2026-12-04 149 → 2027-01-02 154（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e2abb4affc80` · [字段定义](../../DATASET.md)*
