# storkme/hostside

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/storkme/hostside) · [官网](https://hostside.dev) · 个人维护

**在 Firecracker microVM 中运行 AI agent 代码、凭证留在宿主机**

hostside 在用户自管的 Linux 宿主机上为每个 agent 分配独立 Firecracker microVM：guest 默认无网卡、无密钥，数据只经控制 HTTP API、宿主侧 SOCKS5 代理（按 profile 白名单放行域名）与能力网关三条路径出站，每条路径在宿主机上检查、限制并记录。组件含 broker、runner、guest agent、per-guest proxy、capability gateway 与配置检查工具。状态为 alpha，仅支持带 KVM 的 x86-64 Linux，未经外部安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每 agent 独立 Firecracker microVM，默认无网络卡与凭证
- 控制/网络/能力三条受检出站路径，均在宿主机记录
- broker 提供 HTTP API、用量账本与 SQLite 审计
- 能力网关以宿主机持有的凭证代执行命名操作（如 push、单次 API 请求）

## 适用场景

- 让 coding agent 执行代码而不把 API key 放进沙箱
- 自托管环境下限制 agent 可访问的域名与操作
- 为 agent 工具链提供可审计的一次性执行沙箱

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L5: hostside gives each agent a Firecracker microVM of its own, on a Linux
> L17: 1. **Control.** Your tooling calls the broker's HTTP API to create a sandbox,
> L34: **Status: alpha.** It is self-hosted and runs on Linux with KVM only (x86-64).

## 星数曲线

```mermaid
xychart-beta
    title "storkme/hostside 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-10 11 → 2026-12-12 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `1f25e888e5fe` · [字段定义](../../DATASET.md)*
