# gumieri/nenya

⭐ 38 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/gumieri/nenya) · 个人维护

**给本地 AI 编码客户端做密钥脱敏与多供应商路由的 API 网关**

用 Go 编写的轻量 API 网关/代理，部署在本地 AI 编码客户端（Cursor/OpenCode/Aider 等）与上游 LLM 供应商之间。核心机制：请求离开本机前用 Tier-0 正则脱敏 AWS 密钥、GitHub token 等秘密；可选熵过滤、TF-IDF 剪枝与摘要压缩上下文；跨供应商路由带熔断、故障转移、响应缓存与 SSE 流式转发；另提供可选的提示注入检测、出口管控与 MCP 工具参数校验。单个静态二进制，零运行时依赖，支持 RBAC 与 mlock/seccomp 加固。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tier-0 正则秘密脱敏（AWS key、GitHub token、密码等）始终开启
- 23 个内置供应商适配器，兼容 OpenAI/Anthropic Chat Completions API 的任何供应商
- 路由含熔断、流头故障转移、粘性会话与响应缓存
- 可选提示注入检测、出口管控、金丝雀绊线与 MCP 参数守卫

## 适用场景

- 本地编码客户端上云前自动脱敏源代码与凭证中的秘密
- 多个 LLM 供应商之间做故障转移与降本路由
- 对 agent 的 MCP 工具调用做参数校验与出口管控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI coding clients transmit your source code, prompts, and credentials to cloud LLM providers on every request. Nenya
> L9: **Compatible with any provider that implements the OpenAI Or Anthropic Chat Completions API.** For 23 providers we s

## 星数曲线

```mermaid
xychart-beta
    title "gumieri/nenya 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-24 38 → 2026-12-23 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b2c548467ef3` · [字段定义](../../DATASET.md)*
