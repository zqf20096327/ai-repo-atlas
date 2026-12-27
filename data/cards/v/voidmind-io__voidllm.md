# voidmind-io/voidllm

⭐ 153 · Go · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**给自托管 LLM 团队的隐私优先代理网关**

自托管的 LLM 代理与 AI 网关，介于应用与多个 LLM 提供商之间，提供 org/team/key 层级 RBAC、虚拟 API key、用量与成本追踪、限流与预算控制、模型别名路由、多部署负载均衡与自动故障转移。架构上零知识：不存储任何 prompt 或响应内容，仅记录元数据。单个 Go 二进制即可运行，内置 Web 控制台、MCP 网关与 WASM 沙箱化的 Code Mode。以 BSL 1.1 许可发布，Pro/Enterprise 功能为付费项。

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

- 零知识代理架构：不落盘存储 prompt/响应，仅记录元数据
- 内置 PII 匿名化与 org/team/user/key 四级 RBAC、限流与预算
- 多提供商路由：模型别名、负载均衡、自动故障转移
- MCP 网关：代理外部 MCP 服务器，Code Mode 以 WASM 沙箱 JS 编排多工具调用

## 适用场景

- 为团队统一管理多家 LLM 提供商的接入、key 与预算
- 因隐私或合规要求不能记录 prompt 的场景（如 GDPR）
- 自托管 vLLM/Ollama 与托管服务混用时的统一控制面
- 通过 MCP 网关集中管控外部 MCP 服务器访问

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **A privacy-first LLM proxy and AI gateway for teams that take control seriously.**
> L15: VoidLLM is a self-hosted LLM proxy that sits between your applications and LLM providers - OpenAI, Anthropic, Azure
> L131: |MCP gateway|Proxy external MCP servers with access control and session management|

## 星数曲线

```mermaid
xychart-beta
    title "voidmind-io/voidllm 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 147 --> 154
    line [150, 149, 148, 149, 150, 151, 152, 153, 153]
```

2026-11-28 150 → 2026-12-27 153（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `59b1b394a8ae` · [字段定义](../../DATASET.md)*
