# bendanxiaogou520/dsh-mcp-monitor

⭐ 3 · HTML · MIT · 推送 2026-12-28 · [GitHub](https://github.com/bendanxiaogou520/dsh-mcp-monitor) · 个人维护 · 中文 README

**Antigravity 用户的 dsh 子代理调用监控看板与三通道免费回落桥**

以 MCP App（SEP-1865）形式运行在 Antigravity 宿主内的监控面板：当主 Agent 调用 dsh_run 时在聊天区渲染实时计时卡片，并提供分屏与侧边栏总看板（2 秒轮询通道余量、近 100 条历史）。内置 WorkBuddy→Qoder→阿里云百炼的三通道自动降级链路，并在启动子进程前剔除 DEEPSEEK_API_KEY 以避免消耗付费余额。安装需 git clone 后 npm install 与 build，依赖本地已装 @deepseek-ai/dsh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dsh_run 调用时聊天内嵌实时计时卡片与呼吸蓝点
- WorkBuddy→Qoder→阿里云百炼三通道自动降级
- 总看板 2 秒巡检三通道余量与近 100 条历史
- 启动子进程前强制剔除官方付费 API 密钥

## 适用场景

- 在 Antigravity 里查看主 Agent 是否真正调用了 dsh 子代理
- 监控免费通道剩余积分与限流降级状态
- 防止子进程误烧 DEEPSEEK 官方付费余额

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Antigravity 原生 MCP App（SEP-1865）「DSH 监工」面板与三通道无头桥接
> L29:   AGY["Antigravity 宿主"] <-->|"stdio JSON-RPC + ui://monitor.html"| MCP["mcp_server.mjs"]
> L60: |`dsh_run`|在 `dsh` 沙盒执行任务并渲染实时卡片|模型 + UI|

## 星数曲线

```mermaid
xychart-beta
    title "bendanxiaogou520/dsh-mcp-monitor 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c08b515957a3` · [字段定义](../../DATASET.md)*
