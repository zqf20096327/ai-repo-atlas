# PerryLink/dsh-permission-rules

⭐ 139 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**DeepSeek Harness 的声明式工具权限规则插件**

以 DSH 插件形式分发，在 DeepSeek Harness 的 tools/pre-execute waterfall 上为每次 agent 工具调用前置有序 allow/deny/ask YAML 规则，支持工具名 glob、参数 glob/正则、工作区路径、网络维度匹配与 shell 命令 argv 分解；内置不可覆盖的高危 deny/ask 基线，命中与透传均落审计日志，规则文件经 Chokidar 热重载。另提供 Codex 风格子进程网络策略与本地 HTTP/CONNECT 代理。仅日志审计，不向模型上下文注入内容。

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

- YAML 有序规则链：首个匹配胜出，含内置不可覆盖高危基线
- 工具名/参数/路径/网络/agent 身份多维匹配与 shell argv 分解
- 命中与透传均审计落盘，可选 append-only JSONL 账本
- 规则文件热重载与 /rules test 试运行命令

## 适用场景

- 限制 AI agent 执行 git push、删除等破坏性命令
- 管控 shell 子进程的出站网络流量
- 对未命中规则的工具调用交由评审模型或人裁决
- 按工作区分层维护团队权限策略

## 场景标签

 · 领域:AI agent 安全/开发者工具

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：规则裁决已知的，评审模型裁决未知的；另带一套 Codex 风格的进程级网络策略与本地代理，管住 shell 子进程的出站流量。
> L42: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置一份有序的 **`allow` / `deny` / `ask`** 规则列表，并额外注册一个单调拒

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 136 --> 149
    line [140, 141, 142, 143, 145, 144, 145, 147, 148, 138, 137, 139]
```

2026-11-20 140 → 2026-12-19 139（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8b3a88d72f91` · [字段定义](../../DATASET.md)*
