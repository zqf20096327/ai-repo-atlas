# hystax/optscale-kompressor

⭐ 105 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hystax/optscale-kompressor) · 组织维护

**编码 Agent 的本地确定性提示压缩代理：降低 API 账单**

以单个 Rust 二进制运行的代理，位于编码 Agent 与模型提供方之间，删除各轮重复发送的工具输出，并在 Claude Code 运行工具期间维持提供方的提示缓存。提供 `wrap` 命令按会话包裹 codex/claude/opencode/aider 等 CLI，`setup` 命令持久化配置；对 Claude Desktop 采用 TLS 拦截方式接入。README 给出 Terminal-Bench 2.1 上的账单对比数字，覆盖 Linux/macOS/Windows/FreeBSD 安装方式，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制、本地运行、确定性压缩，不含模型
- wrap 命令支持 codex/claude/opencode/aider/cursor 等多种 Agent
- 对 Claude 流量提供提示缓存保持（cache keep-warm）与自适应 TTL
- 作为自启动的 MCP 服务器提供 retrieve 工具，会话内解析 ref 句柄

## 适用场景

- 在使用 Codex 或 Claude Code 时压缩重复工具输出以减少 API 计费
- 订阅额度下用省出的空间容纳更多上下文
- 通过一条命令让多个编码 CLI 的流量都经过压缩代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: OptScale Kompressor sits between a coding agent and its model provider. It
> L7: **Deterministic prompt compression for coding agents, in one Rust binary.**
> L22: kompressor wrap codex

## 星数曲线

```mermaid
xychart-beta
    title "hystax/optscale-kompressor 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 72 --> 108
    line [75, 76, 77, 79, 85, 86, 87, 89, 91, 93, 94, 95, 96, 97, 100, 101, 103, 105, 105]
```

2026-11-28 75 → 2026-12-27 105（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3f3ce4b6157d` · [字段定义](../../DATASET.md)*
