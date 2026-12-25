# rohansx/cloakpipe

⭐ 53 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rohansx/cloakpipe) · [官网](https://cloakpipe.co) · 个人维护

**给 AI Agent 工具调用加规则门控与审计签名的自托管控制面**

一个 Rust 编写的单二进制自托管控制面，部署在 Agent 与其工具之间：用 cloakpipe.manifest.yaml 声明允许调用的工具与参数形状，默认拒绝未声明调用，风险调用挂起等待人工批准，每条决策写入哈希链签名账本并可离线验证。通过 mcp-proxy 包装任意 stdio/HTTP MCP 服务器，策略用 Cedar 编写，本地 SQLite 存储，无需账号。作者明确它不是提示词过滤器、不是沙箱、不是托管服务。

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

- 按 manifest 契约逐一检查工具调用，默认关闭（closed by default），模型不做放行决策
- 风险调用挂起（hold）等待人工逐条批准，支持 shadow 模式与预算控制
- 每条决策为签名+哈希链账本条目，cloakpipe verify 可离线验证审计包
- mcp-proxy 以 stdio/HTTP 包装任意 MCP 服务器，错误 fail closed

## 适用场景

- 阻止 Agent 向非白名单收件人发邮件或调用未声明工具
- 退款等高风险工具调用转人工审批
- 给安全团队提供可离线核验的 Agent 决策审计账本

## 场景标签

 · 领域:AI Agent 安全与治理基础设施

## 证据(README 行号)

> L5: The open-source control plane for AI agents.
> L16: CloakPipe sits between an agent and its tools and checks every tool call
> L27: One Rust binary, local SQLite, no account. No model makes the allow

## 星数曲线

```mermaid
xychart-beta
    title "rohansx/cloakpipe 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-25"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-26 52 → 2026-12-25 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `5ba1b16c2a74` · [字段定义](../../DATASET.md)*
