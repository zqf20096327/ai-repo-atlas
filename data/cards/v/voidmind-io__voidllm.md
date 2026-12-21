# voidmind-io/voidllm

⭐ 151 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**给自托管团队的零知识 LLM 代理与 AI 网关**

以 Go 单二进制运行的自托管 LLM 代理，置于应用与各 LLM 提供商之间：应用走 OpenAI 兼容 API，由代理完成鉴权、RBAC、限流、预算、模型别名解析与负载均衡后路由到 OpenAI/Anthropic/Bedrock/Ollama 等端点。架构上不落盘任何提示词与响应内容，仅记录调用者、模型、token 数与耗时等元数据。提供 Web 管理界面、MCP 网关与 WASM 沙箱的 Code Mode；Pro/Enterprise 付费层增加成本报告、SSO、审计日志等。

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

- 零知识代理：提示词与响应内容不存储不落盘，仅记录元数据
- OpenAI 兼容代理及面向 Claude Code、Codex CLI 的原生 API 转发
- 多提供商路由、负载均衡与自动故障转移
- MCP 网关：代理外部 MCP 服务器并含 WASM 沙箱 Code Mode

## 适用场景

- 团队需要统一管理多家 LLM 提供商的密钥、用量与预算
- 合规场景下不希望提示词被代理记录或持久化
- 自托管 vLLM/Ollama 时需要统一的控制平面与路由
- 为 Claude Code 等 IDE 客户端集中代理 MCP 工具调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **A privacy-first LLM proxy and AI gateway for teams that take control seriously.**
> L49: Your apps speak the OpenAI API to VoidLLM. It authenticates the key, applies RBAC, rate limits and budgets, resolve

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `337a1c7e6879` · [字段定义](../../DATASET.md)*
