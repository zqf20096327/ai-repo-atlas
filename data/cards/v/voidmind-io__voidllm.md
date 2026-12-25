# voidmind-io/voidllm

⭐ 152 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**自托管零知识 LLM 代理与网关：访问控制、用量追踪与隐私保护**

用 Go 编写的自托管 LLM 代理，位于应用与多个 LLM 提供商之间，提供 org/team/user/key 层级 RBAC、虚拟 API key、速率限制、token 与成本预算、模型别名路由、多部署负载均衡与自动故障转移。采用零知识架构：仅存元数据，prompt 与响应内容不落盘。内置 MCP 网关（外部 MCP 服务器代理、访问控制、会话管理）与 WASM 沙箱 Code Mode。部署方式包括二进制、Docker、Helm；提供 Pro/Enterprise/Enterprise Plus 付费版本及 30 天试用。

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

- 零知识架构：prompt/响应内容不存储不落盘，仅记录元数据
- 多提供商路由与多部署负载均衡（round-robin/least-latency/weighted/priority）与自动故障转移
- MCP 网关：代理外部 MCP 服务器，Code Mode 在 WASM 沙箱中编排多工具调用
- RBAC 层级、速率限制、token/成本预算与用量导出（CSV/JSON）

## 适用场景

- 为团队自托管 LLM 基础设施建立统一控制平面与密钥管理
- 因隐私或合规（GDPR）要求不能记录 prompt/响应的场景
- 多提供商环境下实现模型别名、负载均衡与故障转移
- 统一代理与管控 MCP 服务器工具调用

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
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25"]
    y-axis "stars" 147 --> 153
    line [149, 150, 149, 148, 149, 150, 151, 152, 152]
```

2026-11-26 149 → 2026-12-25 152（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2406bbfc5460` · [字段定义](../../DATASET.md)*
