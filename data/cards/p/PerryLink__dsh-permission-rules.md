# PerryLink/dsh-permission-rules

⭐ 141 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供声明式工具调用权限规则的插件**

面向 DeepSeek Harness 的社区插件，在 tools/pre-execute waterfall 上对每次工具调用按有序 allow/deny/ask YAML 规则裁决，并注册单调拒绝 ctx.tools.guard() 与内置高危基线；附带进程级 HTTP/CONNECT 本地代理管束 shell 子进程出站流量。支持工具名 glob、参数 glob/正则、路径匹配、分层合并、配额、热重载与 /rules test 试运行，会话日志可审计，可选 JSONL 账本。适配 DSH 0.4.x，Node ^24.22.3||>=26.13.1，自身不调用任何模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tools/pre-execute 上有序 allow/deny/ask 规则链 + ctx.tools.guard() 单调拒绝
- 内置高危命令/提权/敏感路径基线，默认不可覆盖
- 本地 HTTP/CONNECT 代理执行进程级网络策略（deny-all/whitelist/allow-all/auto）
- Chokidar 热重载、/rules test 离线试跑、enforce:false 试运行模式

## 适用场景

- 限制 AI agent 执行 bash 时禁止 push 到受保护路径
- 管束 agent 派生 shell 子进程的出站网络连接
- 以 dryRun 模式先审计规则命中再实际启用拦截

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：在 `tools/pre-execute` 上按有序 YAML 规则裁决工具调用，并配单调拒绝 `ctx.tools.guard()` 与内
> L35: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置有序的 `allow` / `deny` / `ask` 规则链，并额外注册单调拒绝 `ctx.to
> L78: |单调安全边界|`tools/pre-execute` waterfall + `ctx.tools.guard()` 单调拒绝；内置高危基线默认不可覆盖；策略/状态/审计文件受自保护|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-28", "2026-12-31"]
    y-axis "stars" 136 --> 149
    line [143, 145, 144, 145, 147, 148, 138, 137, 139, 140, 141, 141]
```

2026-12-01 143 → 2026-12-31 141（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ecf2f4204d90` · [字段定义](../../DATASET.md)*
