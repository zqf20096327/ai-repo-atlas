# rohansx/cloakpipe

⭐ 53 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rohansx/cloakpipe) · [官网](https://cloakpipe.co) · 个人维护

**AI agent MCP 工具调用的自托管策略执行网关**

一个 Rust 二进制，插在 agent 与其 MCP 工具服务器之间，对每个 tools/call 按 manifest 声明与可选 Cedar 策略逐层检查：未声明工具/参数默认拒绝、参数绑定到任务上下文、超限操作挂起等待人工签收审批、副作用调用记录幂等键防重复执行；每次决策写入签名哈希链账本，可离线验证。支持 stdio 与 Streamable HTTP 两种传输，可前置多个 MCP 服务器，状态存本地 SQLite，无需账号或网络服务；另提供影子模式生成 manifest、PII 伪名化转换。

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

- manifest 默认关闭：未声明工具与参数一律拒绝，one_of_context 将参数绑定任务上下文
- Cedar 策略文件支持持久计数器限流、时间窗与 @approval 审批规则
- 签名哈希链账本可由审计员离线一条命令验证
- shadow 模式录制流量并用 cloakpipe infer 自动起草 manifest

## 适用场景

- 为生产 agent 的 MCP 工具调用加策略门禁，拦截提示注入引发的越权操作
- 高风险操作（如退款）强制人工签收审批后放行
- 输出可离线核验的决策账本供合规审计
- 用 PII 伪名化转换隐藏调用参数中的个人数据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: A self-hosted policy-enforcement gate for AI agent tool calls.
> L16: decision. CloakPipe sits between the agent and its MCP tool servers and
> L168: `cloakpipe mcp-proxy --upstream "<server command>" --manifest <file>` runs

## 星数曲线

```mermaid
xychart-beta
    title "rohansx/cloakpipe 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-04", "2026-12-23"]
    y-axis "stars" 49 --> 54
    line [50, 52, 53, 53]
```

2026-11-24 50 → 2026-12-23 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5474a4ca9d02` · [字段定义](../../DATASET.md)*
