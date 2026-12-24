# rohansx/cloakpipe

⭐ 53 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rohansx/cloakpipe) · [官网](https://cloakpipe.co) · 个人维护

**给 agent 开发者的自托管工具调用门禁与审计层**

CloakPipe 是一个面向 AI agent 的开源控制平面：位于 agent 与其工具之间，按用户编写的规则检查每一次工具调用，默认关闭；有风险调用挂起等待人工批准，每个决策写入可离线验证的签名账本。以单个 Rust 二进制提供，本地 SQLite 存储，无需账号，允许决策不由模型做出。通过 mcp-proxy 包装任意 MCP 服务器，支持 Claude Code、Cursor、Codex 等接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 manifest 清单检查每次工具调用，默认关闭（closed by default）
- 风险调用挂起，需人工批准该具体调用
- 每个决策生成签名、哈希链账本，可离线验证
- 单个 Rust 二进制 + 本地 SQLite，无账号

## 适用场景

- 拦截被提示注入诱导的越权工具调用
- 对退款等高风险操作强制人工审批
- 为 agent 操作生成可离线核验的审计账本

## 场景标签

 · 领域:AI agent 安全/治理基础设施

## 证据(README 行号)

> L5: The open-source control plane for AI agents.
> L16: CloakPipe sits between an agent and its tools and checks every tool call
> L96: |**Enforce**|`cloakpipe mcp-proxy` wraps any MCP server over stdio or HTTP. Contract, policy, approvals and budgets

## 星数曲线

```mermaid
xychart-beta
    title "rohansx/cloakpipe 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-24"]
    y-axis "stars" 49 --> 54
    line [50, 52, 53, 53]
```

2026-11-25 50 → 2026-12-24 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ff7f0dacb76a` · [字段定义](../../DATASET.md)*
