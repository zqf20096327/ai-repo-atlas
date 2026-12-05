# PerryLink/dsh-permission-rules

⭐ 144 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供声明式工具调用权限规则的插件**

挂载在 DeepSeek Harness 的 tools/pre-execute waterfall 上的插件：用户以 YAML 编写有序 allow/deny/ask 规则链，按工具名、参数 glob/正则、工作区路径、agent 身份等维度匹配每次工具调用，首个命中生效；ask 走官方审批接缝由评审模型或人裁决。另内置本地 HTTP/CONNECT 代理，按网络规则或三档预设模式治理 shell 子进程出站流量。每次命中与透传写会话审计日志，支持热重载、试运行模式与内置高危基线。通过 dsh plugin 命令或 DSH Desktop 市场安装。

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

- YAML 有序规则链，首个匹配命中，支持 glob/正则/路径/网络多维匹配
- 内置本地 HTTP/CONNECT 代理治理 shell 子进程出站流量
- 每次命中与透传落盘 permissionRules/decision 审计事件
- 热重载、试运行（enforce:false）、内置高危 deny/ask 基线

## 适用场景

- 限制 AI agent 可执行的工具调用与命令范围
- 管控 shell 子进程的网络出站目标
- 跨会话聚合审计 agent 的权限裁决记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L40: `dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置一份有序的 **`allow` / `deny` / `ask`** 规则列表——确定、即时、可审计
> L92: - **`ask`** 走官方审批接缝（挂载 `dsh-auto-review` 用第二模型作答，或由人作答；两者皆无时 harness 失败关闭）。
> L108: |`tools/pre-execute`|listener|首个匹配的 allow/deny/ask 规则 + 网络 URL 候选抽取|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 123 --> 147
    line [136, 125, 135, 136, 137, 138, 140, 141, 142, 143, 145, 144, 144]
```

2026-11-02 136 → 2026-12-05 144（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c7d5682e5193` · [字段定义](../../DATASET.md)*
