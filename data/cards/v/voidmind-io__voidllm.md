# voidmind-io/voidllm

⭐ 151 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**自托管 LLM 代理与 AI 网关：多提供商路由、密钥与用量管理**

用 Go 编写的自托管 LLM 代理，部署在应用与 LLM 提供商之间，应用以 OpenAI 兼容 API 调用它。提供虚拟 API 密钥与 RBAC（org/team/user/key 层级）、按密钥/团队的用量与成本追踪、速率限制与令牌预算、模型别名、多部署负载均衡与自动故障转移。零知识架构：不存储、不记录任何提示词与响应内容，仅记录元数据。另提供 MCP 网关与 WASM 沙箱化的 Code Mode。部署方式含 Docker Compose、Helm、二进制与源码。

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

- 零知识代理架构：提示词内容不经磁盘，仅记录元数据
- OpenAI 兼容代理，支持原生 Anthropic/OpenAI 编码代理 API 转发
- 多部署负载均衡（round-robin/least-latency/weighted/priority）与熔断故障转移
- MCP 网关与 WASM 沙箱 Code Mode 编排多工具调用

## 适用场景

- 团队统一管理共享的 LLM API 密钥与预算，避免密钥散落在 Slack
- 合规场景下需要代理但不记录提示词与响应内容
- 自托管 vLLM/Ollama 与托管提供商混合使用时统一控制面
- 为 Claude Code、Codex CLI 等编码代理提供网关接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: VoidLLM is a self-hosted LLM proxy that sits between your applications and LLM providers - OpenAI, Anthropic, Azure
> L49: Your apps speak the OpenAI API to VoidLLM. It authenticates the key, applies RBAC, rate limits and budgets, resolve
> L54: - Self-host LLM infrastructure (vLLM, Ollama) or use managed providers and need one control plane

## 星数曲线

```mermaid
xychart-beta
    title "voidmind-io/voidllm 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 147 --> 152
    line [148, 149, 150, 149, 148, 149, 150, 151, 151]
```

2026-11-22 148 → 2026-12-21 151（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `83a5d8910ddf` · [字段定义](../../DATASET.md)*
