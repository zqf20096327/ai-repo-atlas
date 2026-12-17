# yuseferi/token-defrag

⭐ 23 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yuseferi/token-defrag) · [官网](https://github.com/yuseferi/token-defrag) · 个人维护

**为 Claude Code/OpenCode 会话估算并压缩重复上下文 token 的 CLI 工具**

面向使用 Claude Code 与 OpenCode 的开发者：agent 每轮重发全部会话，该工具通过旧轮摘要、大体积工具输出裁剪、JSON 压缩、终端噪声清理等规则削减重复上下文。提供离线估算（读取本地 transcript 与数据库，只读）、shadow 模式测量，以及针对 Claude Code 的可选 live 重写（经由 ANTHROPIC_BASE_URL 回环代理）。缓存感知：重写存储并逐字节重放以保持 prompt cache 命中。发布为静态 Go 二进制，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线估算读取本地记录，输出成本与可节省额度报告（--json 机器可读）
- shadow 模式逐字节转发请求并从响应读取用量，不改变请求
- live 模式经回环代理重写请求，重写冻结并逐字节重放以保持缓存命中
- 单静态二进制覆盖 macOS/Linux（arm64/amd64），无遥测

## 适用场景

- 长会话调试/重构前先离线估算能省多少 token 成本
- 在 Claude Code 中开启 live 重写压缩旧轮次与工具输出
- 审计 agent 会话中重复读取上下文的实际开销

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L13: **Claude Code:** opt-in live rewriting · **OpenCode:** offline estimates and shadow measurements, including Bedrock
> L164: |How TokenDefrag sees requests|A loopback proxy via `ANTHROPIC_BASE_URL`, started by `tokendefrag claude`|A plugin
> L165: |Providers|Anthropic API, Pro/Max logins, an existing gateway|Every OpenCode provider, including Bedrock, which a 

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/token-defrag 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 8 --> 24
    line [9, 21, 20, 22, 23, 23]
```

2026-11-29 9 → 2026-12-17 23（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1a3864d03250` · [字段定义](../../DATASET.md)*
