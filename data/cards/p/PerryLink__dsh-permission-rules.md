# PerryLink/dsh-permission-rules

⭐ 141 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 组织维护 · 中文 README

**给 DeepSeek Harness 加声明式工具权限规则的插件**

面向 DeepSeek Harness 的社区插件，在 tools/pre-execute waterfall 上按有序 YAML 规则（allow/deny/ask）裁决每次工具调用，匹配维度覆盖工具名 glob、参数 glob/正则、工作区路径、agent 类型等；另注册单调拒绝 ctx.tools.guard() 与内置高危基线，并附带本地 HTTP/CONNECT 代理管束 shell 子进程出站流量。规则文件支持热重载、试运行与 JSONL 审计账本。需 DSH 0.4.0-rc.1 区间与 Node 24/26，插件自身不调用任何模型。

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

- 在 tools/pre-execute 上按首个匹配胜出的有序 YAML 规则链裁决工具调用
- ask 走官方审批接缝，失败关闭，绝不静默放行
- 内置不可覆盖的高危命令/敏感路径基线与策略文件自保护
- 本地 HTTP/CONNECT 代理执行进程级网络策略，零遥测

## 适用场景

- 限制 agent 执行 git push 等破坏性命令并要求人工确认
- 管控 shell 子进程的出站网络白名单
- 对团队 agent 会话留一份可审计的授权记录

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：在 `tools/pre-execute` 上按有序 YAML 规则裁决工具调用，并配单调拒绝 `ctx.tools.guard()` 与内
> L35: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置有序的 `allow` / `deny` / `ask` 规则链，并额外注册单调拒绝 `ctx.to
> L143: `ask` 走官方审批接缝，由人类审批作答；既无 `dsh-auto-review` 也无人类 answerer 时 harness 失败关闭，绝不静默放行。本插件自身不调用任何模型。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-28", "2026-12-29"]
    y-axis "stars" 136 --> 149
    line [143, 145, 144, 145, 147, 148, 138, 137, 139, 140, 141, 141]
```

2026-11-30 143 → 2026-12-29 141（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6635366be475` · [字段定义](../../DATASET.md)*
