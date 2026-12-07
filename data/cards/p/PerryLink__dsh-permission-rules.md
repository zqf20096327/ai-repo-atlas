# PerryLink/dsh-permission-rules

⭐ 144 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**给 DeepSeek Harness 加声明式工具权限规则的插件**

面向 DeepSeek Harness 的社区插件，在 tools/pre-execute 瀑布上为每次工具调用前置一份有序 allow/deny/ask 规则，首个匹配命中；未命中走官方审批接缝交由评审模型或人裁决。规则用 YAML 编写，支持工具名 glob、参数 glob/正则、工作区路径、网络维度匹配，含内置高危基线、试运行模式、热重载与仅日志审计。另带进程级本地 HTTP/CONNECT 代理治理 shell 子进程出站流量。经 dsh plugin 命令安装，也提供 npm 发布版与 DSH Desktop 市场。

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

- 有序规则链首个匹配命中，YAML 声明 allow/deny/ask
- 匹配维度覆盖工具名、agent 身份、参数、工作区路径与网络（domains/ips/ports/schemes）
- 内置高危基线默认开启，支持试运行（enforce:false）与热重载
- 每次命中与透传写入 permissionRules/decision 仅日志审计事件

## 适用场景

- 给 AI 编码助手的工具调用设白名单，阻断 git push 到受保护路径等操作
- 治理 shell 子进程的出站网络流量，按域名/端口放行或拦截
- 用 /rules test 预演规则命中情况再上线
- 跨会话聚合权限裁决日志做策略审计

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的 Claude Code 风格声明式权限中间件：规则裁决已知的，评审模型裁决未知的；另带一套 Codex 风格的进程级网络策略与本地代理，管住 shell 子进程的出站流量。
> L40: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置一份有序的 **`allow` / `deny` / `ask`** 规则列表——确定、即时、可审计

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 123 --> 147
    line [125, 135, 136, 137, 138, 140, 141, 142, 143, 145, 144, 144]
```

2026-11-07 125 → 2026-12-07 144（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `752388a0a272` · [字段定义](../../DATASET.md)*
