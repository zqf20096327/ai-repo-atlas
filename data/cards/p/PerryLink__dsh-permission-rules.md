# PerryLink/dsh-permission-rules

⭐ 139 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**DeepSeek Harness 的声明式工具权限中间件插件**

以 DSH 插件形式挂载在 DeepSeek Harness 的 tools/pre-execute waterfall 上，为每次 agent 工具调用执行 YAML 声明的有序 allow/deny/ask 规则，支持工具名 glob、参数 glob/正则、工作区路径、网络域名等多维匹配；未命中规则走官方审批接缝（评审模型或人工）。另含进程级网络策略：shell 子进程出站流量经内置本地 HTTP/CONNECT 代理按规则裁决，命中与透传均审计落盘，支持热重载、试运行与逐工具配额。面向使用 DeepSeek Harness 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明式 allow/deny/ask 规则，首个匹配胜出，单调 deny guard 防绕过
- 内置不可覆盖的高危操作基线规则集，默认开启
- 内置本地 HTTP/CONNECT 代理治理 shell 子进程出站流量（deny-all/whitelist/allow-all）
- 命中与透传审计落盘，支持热重载、试运行模式与 /rules 诊断命令

## 适用场景

- 限制 agent 执行 git push 等破坏性命令或访问敏感路径
- 管控 shell 子进程的出站网络访问（白名单域名/端口）
- 审计 AI agent 每次工具调用的放行与拦截记录
- 用第二模型或人工裁决规则未覆盖的未知调用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：规则裁决已知的，评审模型裁决未知的；另带一套 Codex 风格的进程级网络策略与本地代理，管住 shell 子进程的出站流量。
> L42: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置一份有序的 **`allow` / `deny` / `ask`** 规则列表，并额外注册一个单调拒

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 136 --> 149
    line [140, 141, 142, 143, 145, 144, 145, 147, 148, 138, 137, 139, 139]
```

2026-11-21 140 → 2026-12-20 139（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `93a4673ccadf` · [字段定义](../../DATASET.md)*
