# rohansx/cloakpipe

⭐ 53 · Rust · MIT · 推送 2026-11-25 · [GitHub](https://github.com/rohansx/cloakpipe) · [官网](https://cloakpipe.co) · 个人维护

**AI agent 工具调用的自托管策略执行网关与审计层**

以单个 Rust 二进制运行的 MCP 代理，置于 agent 与 MCP 工具服务器之间，依据用户预先声明的 manifest（可配 Cedar 策略文件）检查每个 tools/call：默认关闭、未声明即拒绝，支持参数绑定任务上下文、人工审批流、副作用去重与幂等键。每个决策写入签名哈希链账本，可离线导出验证。支持 stdio 与 Streamable HTTP 两种传输，可同时前置多个上游服务器，状态存于本地 SQLite，无需账号或网络服务，另提供 PII 假名化选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- manifest 声明式契约：未声明的工具/参数默认拒绝
- Cedar 策略文件支持速率限制等按参数契约无法表达的规则
- 签名哈希链账本，cloakpipe verify 离线审计
- shadow 模式采集实际调用自动推断 manifest 草稿

## 适用场景

- 为生产环境的 AI agent 工具调用加策略门禁
- 对高风险操作（如退款）要求人工签收审批
- 为合规审计导出并离线核验 agent 决策记录
- CI 中用 infer --diff 检查新流量是否符合契约

## 场景标签

 · 领域:LLM 基础设施/agent 治理

## 证据(README 行号)

> L5: A self-hosted policy-enforcement gate for AI agent tool calls.
> L15: decision. CloakPipe sits between the agent and its MCP tool servers and
> L28: It is one Rust binary that wraps any MCP server (stdio or Streamable HTTP,

## 星数曲线

```mermaid
xychart-beta
    title "rohansx/cloakpipe 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 48 --> 54
    line [49, 50, 52, 53, 53]
```

2026-11-02 49 → 2026-12-05 53（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `dbdb43dc6412` · [字段定义](../../DATASET.md)*
