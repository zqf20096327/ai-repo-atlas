# PerryLink/dsh-permission-rules

⭐ 140 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的声明式工具权限规则插件**

以 DeepSeek Harness 插件形式分发，在 tools/pre-execute 瀑布上按有序 YAML 规则对工具调用做 allow/deny/ask 三态裁决，支持工具名 glob、参数 glob/正则、工作区路径等匹配维度，未命中规则交给官方审批接缝。内置高危命令基线、本地 HTTP/CONNECT 代理治理 shell 子进程出站、会话日志审计与热重载；规则求值不调用模型，零遥测。要求 DSH >=0.2.2 <0.4.0 与特定 Node 版本。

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

- 有序 allow/deny/ask 规则链，首个匹配胜出，配单调拒绝 ctx.tools.guard()
- 工具名 glob、参数 glob/regex、路径、语义 effects、会话 profiles 等多维匹配
- 内置不可覆盖的高危命令基线与进程级网络策略代理
- /rules test 试运行、Chokidar 热重载与仅日志审计

## 适用场景

- 限制 agent 执行 git push 或访问敏感路径等危险操作
- 约束 shell 子进程的出站网络到白名单域名
- 对 agent 工具调用保留可审计的放行/拒绝记录

## 场景标签

 · 领域:开发者工具/Agent 安全

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：在 `tools/pre-execute` 上按有序 YAML 规则裁决工具调用，并配单调拒绝 `ctx.tools.guard()` 与内
> L31: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置有序的 `allow` / `deny` / `ask` 规则链，并额外注册单调拒绝 `ctx.to

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 136 --> 149
    line [142, 143, 145, 144, 145, 147, 148, 138, 137, 139, 140, 140]
```

2026-11-25 142 → 2026-12-24 140（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e8438645ac45` · [字段定义](../../DATASET.md)*
