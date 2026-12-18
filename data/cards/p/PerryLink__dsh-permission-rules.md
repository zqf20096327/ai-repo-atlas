# PerryLink/dsh-permission-rules

⭐ 137 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供声明式工具调用权限规则的插件**

以 DeepSeek Harness 插件形式运行的权限中间件：在 tools/pre-execute waterfall 上为每次工具调用前置有序 allow/deny/ask 规则，规则由用户以 YAML 编写，按工具名、参数 glob/正则、工作区路径等维度匹配，首个命中生效；未命中调用交由官方审批接缝裁决。另含 Codex 风格的进程级网络策略，shell 子进程出站流量经内置本地 HTTP/CONNECT 代理按网络规则裁决，每次命中与透传均写入会话审计日志与可选 JSONL 账本，规则文件支持热重载。安装依赖 dsh plugin 命令或 DSH Desktop 市场。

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

- YAML 声明的有序 allow/deny/ask 规则，首个匹配胜出
- 内置不可覆盖的高危 deny/ask 基线与单调拒绝 guard
- shell 子进程出站流量经本地 HTTP/CONNECT 代理裁决（deny-all/whitelist/allow-all/auto）
- 命中与透传均审计落盘，可选 append-only JSONL 账本

## 适用场景

- 限制 agent 可执行的工具与命令，拦截 git push 等破坏性操作
- 控制 shell 子进程的出站网络流量目标
- 对权限裁决做会话日志与账本级别的审计留痕
- 在多个项目中按目录分层合并权限规则

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：规则裁决已知的，评审模型裁决未知的；另带一套 Codex 风格的进程级网络策略与本地代理，管住 shell 子进程的出站流量。
> L42: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置一份有序的 **`allow` / `deny` / `ask`** 规则列表，并额外注册一个单调拒
> L94: - **`ask`** 走官方审批接缝（挂载外部 `dsh-auto-review` 用第二模型作答，或由人作答；两者皆无时 harness 失败关闭）。官方原生 `auto` permission preset 是 pre-ex

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 136 --> 149
    line [138, 140, 141, 142, 143, 145, 144, 145, 147, 148, 138, 137, 137]
```

2026-11-19 138 → 2026-12-18 137（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cbe2abbf9069` · [字段定义](../../DATASET.md)*
