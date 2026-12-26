# PerryLink/dsh-permission-rules

⭐ 140 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供声明式工具调用权限规则**

面向 DeepSeek Harness 的社区插件，在 tools/pre-execute waterfall 上按有序 YAML 规则裁决工具调用，支持 allow/deny/ask 三态、工具名 glob、参数 glob/正则、工作区路径匹配与内置高危基线；ask 交给官方审批接缝，插件自身不调用任何模型。另带进程级网络策略与本地 HTTP/CONNECT 代理管束 shell 子进程出站流量，支持热重载、试运行、会话日志审计与 JSONL 账本。需 DSH 特定版本与 Node 24/26。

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

- 有序 allow/deny/ask YAML 规则链，首个匹配胜出，配单调拒绝 ctx.tools.guard()
- 匹配维度覆盖工具名、agents、params、paths、effects、profiles、宿主条件与 shell argv
- 内置高危基线默认不可覆盖，支持分层合并、逐工具配额与坏规则隔离
- 本地 HTTP/CONNECT 代理执行进程级网络策略，管束 shell 子进程出站

## 适用场景

- 限制 AI agent 只能运行白名单内的 shell 命令和访问路径
- 对敏感操作（如 git push 到受保护路径）弹人工审批
- 管控 agent 派生子进程的出站网络连接到指定域名与端口
- 对权限规则变更做会话审计与账本存证

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：在 `tools/pre-execute` 上按有序 YAML 规则裁决工具调用，并配单调拒绝 `ctx.tools.guard()` 与内
> L31: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置有序的 `allow` / `deny` / `ask` 规则链，并额外注册单调拒绝 `ctx.to

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26"]
    y-axis "stars" 136 --> 149
    line [143, 145, 144, 145, 147, 148, 138, 137, 139, 140, 140]
```

2026-11-27 143 → 2026-12-26 140（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `37dc7d734949` · [字段定义](../../DATASET.md)*
