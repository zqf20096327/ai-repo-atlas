# xinbetween/flowlight

⭐ 13 · Swift · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/xinbetween/flowlight) · [官网](http://flowlight.xinbetween.com/) · 个人维护

**macOS 原生网络监控：看清 AI agent 把数据发到哪**

Flowlight 是 macOS 原生网络监控与策略工具：将应用、编码 agent 及其启动的工具、MCP 服务器、网关的流量归因到具体目的地，历史存于本地 SQLite，无遥测、无账号。提供按 agent 的 allowlist、可解释告警、网络规则与签名策略包；Network Extension 模式可在连接建立前拦截，另有可选本地 HTTPS 检查、guardrails 与 mock 响应。面向想审计 agent 网络行为的 macOS 15+ 用户，GPL-3.0 开源，经 Homebrew 或 DMG 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程血缘归因：子进程工具与 MCP 服务器归属到发起的 agent
- 按 agent 的 allowlist 在 Network Extension 下可拒绝越界连接
- Agent Advisories 本地扫描 agent 配置中的过宽权限设置
- 本地问答：模型仅获得只读查询工具，不接触历史数据库

## 适用场景

- 查看 Claude Code 等编码 agent 实际访问了哪些域名
- 为 agent 设 allowlist 并在越界时告警或阻断
- 审查 agent 配置文件中值得复核的权限设置
- 将流量历史导出 CSV 做本地审计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: Flowlight is a native network monitor for macOS. It traces observed traffic from apps and coding agents through tool
> L44: Flowlight is a monitor and policy tool for software you choose to run. It is not a sandbox or a defence against an
> L214: Use an on-device model, a local Ollama/LM Studio/llama.cpp endpoint, or your own Anthropic, OpenAI, Gemini, or com

## 星数曲线

```mermaid
xychart-beta
    title "xinbetween/flowlight 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `82d1504bf459` · [字段定义](../../DATASET.md)*
