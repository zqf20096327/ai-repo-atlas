# PerryLink/dsh-permission-rules

⭐ 139 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供声明式工具调用权限规则插件**

社区维护的 DeepSeek Harness 插件（与官方无关），在 tools/pre-execute waterfall 上按有序 YAML 规则对工具调用做 allow/deny/ask 三态裁决，支持工具名 glob、参数 glob/正则、路径匹配，内置高危命令基线与单调拒绝 guard，规则文件支持热重载与试运行，并提供本地 HTTP/CONNECT 代理管束 shell 子进程出站流量。通过 dsh plugin 命令安装，零原生依赖；自身不调用任何模型，裁决为纯内存首个匹配遍历。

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

- tools/pre-execute 上有序 allow/deny/ask 规则链，首个匹配胜出
- 内置高危基线默认不可覆盖，支持分层合并、配额与 Chokidar 热重载
- 本地 HTTP/CONNECT 代理治理 shell 子进程出站（deny-all/whitelist/allow-all/auto）
- /rules 命令支持 list/test/doctor/quotas/network 等子命令与多语言输出

## 适用场景

- 限制 agent 执行的 shell 命令范围，例如禁止 push 到受保护路径
- 管束插件派生子进程的出站网络访问白名单
- 对规则改动做试运行审计后再启用强制模式
- 为工具调用决策留存会话日志或 JSONL 账本审计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：在 `tools/pre-execute` 上按有序 YAML 规则裁决工具调用，并配单调拒绝 `ctx.tools.guard()` 与内
> L29: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置有序的 `allow` / `deny` / `ask` 规则链，并额外注册单调拒绝 `ctx.to
> L137: `ask` 走官方审批接缝，由人类审批作答；既无 `dsh-auto-review` 也无人类 answerer 时 harness 失败关闭，绝不静默放行。本插件自身不调用任何模型。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22"]
    y-axis "stars" 136 --> 149
    line [141, 142, 143, 145, 144, 145, 147, 148, 138, 137, 139, 139]
```

2026-11-23 141 → 2026-12-22 139（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `33bd9f8edf29` · [字段定义](../../DATASET.md)*
