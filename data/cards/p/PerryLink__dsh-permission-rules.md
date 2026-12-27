# PerryLink/dsh-permission-rules

⭐ 141 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供声明式工具调用权限规则**

一个面向 DeepSeek Harness 的社区插件（与官方无关），在 tools/pre-execute 上按有序 YAML 规则对每次工具调用做 allow/deny/ask 三态裁决，支持工具名 glob、参数 glob/正则、路径匹配与会话条件，并内置不可覆盖的高危命令基线；未命中规则时交给官方审批接缝。另提供进程级 HTTP/CONNECT 代理治理 shell 子进程出站流量、会话日志审计与热重载。插件自身不调用任何模型。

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

- 有序 YAML 规则链的三态裁决与单调拒绝 ctx.tools.guard()
- 工具名/参数/路径/agents/effects 等多维度匹配与内置高危基线
- 本地 HTTP/CONNECT 代理执行进程级网络策略（deny-all/whitelist 等）
- /rules 命令试跑、审计日志与 Chokidar 热重载

## 适用场景

- 限制 agent 执行 git push、提权等危险命令
- 控制 shell 子进程的出站网络访问范围
- 对 AI agent 的工具调用留审计记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：在 `tools/pre-execute` 上按有序 YAML 规则裁决工具调用，并配单调拒绝 `ctx.tools.guard()` 与内
> L31: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置有序的 `allow` / `deny` / `ask` 规则链，并额外注册单调拒绝 `ctx.to

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-27"]
    y-axis "stars" 136 --> 149
    line [143, 145, 144, 145, 147, 148, 138, 137, 139, 140, 140]
```

2026-11-28 143 → 2026-12-27 140（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `84e4229072d4` · [字段定义](../../DATASET.md)*
