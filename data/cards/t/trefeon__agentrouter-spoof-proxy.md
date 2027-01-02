# trefeon/agentrouter-spoof-proxy

⭐ 72 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/trefeon/agentrouter-spoof-proxy) · 个人维护

**把 AgentRouter 模型转成本地 OpenAI 兼容 API 的反向代理**

Go 编写的单二进制反向代理，将 AgentRouter 的 Claude/OpenAI 系列模型暴露为本地 OpenAI 兼容端点。通过伪装第一方 CLI 头（SPOOF_PROFILE 可选 opencode/claude-code/codex 等 16 种）绕过 WAF 并维护 acw_tc cookie。提供 SSE 流式转发、指数退避重试、模型健康自动摘除与 60s 恢复探测、thinking 标签剥离、内置管理面板（状态/日志/客户端配置生成）。默认仅绑定 localhost，可选 token 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 伪造 CLI 请求头绕过 WAF，16 种 SPOOF_PROFILE 可选
- 自动模型健康摘除与后台 60 秒恢复探测
- 内置管理面板：状态、日志、多格式客户端配置生成
- SSE 流式转发含背压与空闲看门狗

## 适用场景

- 在 9Router 等工具中以 OpenAI 兼容方式接入 AgentRouter 模型
- 本地开发时为 Claude Code/opencode 等 CLI 提供统一端点
- 需要 WAF cookie 维持与模型故障自动切换的场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Cross-platform reverse proxy in Go that bypasses the AgentRouter WAF by spoofing first-party CLI headers (default op
> L104: |`/v1/chat/completions`|POST|OpenAI Chat Completions, proxied|

## 星数曲线

```mermaid
xychart-beta
    title "trefeon/agentrouter-spoof-proxy 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 72]
```

2026-12-13 72 → 2027-01-02 72（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f50c162af2ea` · [字段定义](../../DATASET.md)*
