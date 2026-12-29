# voidmind-io/voidllm

⭐ 153 · Go · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**自托管 LLM 代理与网关：访问控制、用量追踪、PII 脱敏**

用 Go 编写的自托管 LLM 代理，位于应用与各 LLM 提供商之间，提供 OpenAI 兼容接口。核心机制：零知识架构，不存储/记录任何 prompt 与响应内容，只记录元数据；内置 PII 匿名化、组织/团队/密钥四级 RBAC、速率限制与预算控制、多部署负载均衡与故障转移、MCP 网关与用量追踪。单个 Go 二进制即可运行，也提供 Docker 与 Helm 部署。采用 BSL 1.1 许可，Pro/Enterprise 功能按订阅收费，面向需要对 LLM 使用做合规治理的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零知识代理：prompt/响应内容不落盘，仅记录元数据
- org/team/user/key 四级 RBAC 与速率限制、token 预算
- 多提供商路由：别名、负载均衡、自动故障转移
- MCP 网关：外部 MCP 服务器代理、访问控制与 Code Mode（WASM 沙箱 JS 编排）

## 适用场景

- 团队统一管理多个 LLM 提供商的密钥、用量与预算
- 合规要求不允许记录 prompt 内容的场景
- 自托管 vLLM/Ollama 与托管提供商的统一控制面
- 为 AI 编码代理提供 MCP 网关与工具访问控制

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **A privacy-first LLM proxy and AI gateway for teams that take control seriously.**
> L15: VoidLLM is a self-hosted LLM proxy that sits between your applications and LLM providers - OpenAI, Anthropic, Azure
> L25: > **Privacy-First by Design:** VoidLLM is a zero-knowledge LLM proxy - it never stores, logs, or persists any promp

## 星数曲线

```mermaid
xychart-beta
    title "voidmind-io/voidllm 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-29"]
    y-axis "stars" 147 --> 154
    line [150, 149, 148, 149, 150, 151, 152, 153, 153]
```

2026-11-30 150 → 2026-12-29 153（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `93531ee5fa27` · [字段定义](../../DATASET.md)*
