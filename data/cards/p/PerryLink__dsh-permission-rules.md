# PerryLink/dsh-permission-rules

⭐ 139 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**给 DeepSeek Harness 写 YAML 权限规则的开发者插件**

一个面向 DeepSeek Harness 的社区插件，在 tools/pre-execute 瀑布上为每次工具调用前置有序的 allow/deny/ask YAML 规则，支持工具名 glob、参数 glob/正则、工作区路径、网络域等匹配维度，并附进程级 HTTP/CONNECT 代理治理 shell 子进程出站流量。每次命中与透传均写审计日志，支持 Chokidar 热重载、试运行模式、内置不可覆盖的高危基线规则，可通过 dsh plugin/npm/tarball 三通道安装。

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

- 有序 allow/deny/ask YAML 规则，首个匹配生效，支持热重载与试运行
- 匹配维度覆盖工具名、参数 glob/正则、路径、agent 身份、网络 domains/ips/ports
- 内置本地 HTTP/CONNECT 代理按 deny-all/whitelist/allow-all 三档裁决子进程出站
- 每次命中与透传审计落盘，可选 append-only JSONL 账本

## 适用场景

- 限制 agent 执行 git push 等破坏性命令到敏感路径
- 用白名单模式管住 shell 子进程的出站网络流量
- 审计并复查 agent 会话中每次工具调用与放行记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：规则裁决已知的，评审模型裁决未知的；另带一套 Codex 风格的进程级网络策略与本地代理，管住 shell 子进程的出站流量。
> L42: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置一份有序的 **`allow` / `deny` / `ask`** 规则列表，并额外注册一个单调拒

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2b393820fb8a` · [字段定义](../../DATASET.md)*
