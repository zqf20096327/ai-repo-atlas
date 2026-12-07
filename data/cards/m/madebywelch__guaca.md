# madebywelch/guaca

⭐ 60 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/madebywelch/guaca) · [官网](https://guaca.bot/) · 个人维护

**自托管多 agent 协作组：后台静默干活，重要事项才通知你**

在自有 Mac 或服务器容器内运行的 agent 群组应用（桌面端 + guacad 守护进程）：向一个 agent 提问后，agent 之间互相移交与协作完成任务，需要用户决策或成批完成的工作通过通知/手机推送送达。agent 具有独立记忆与状态（工作/等待/卡住/休眠）以头像表情呈现；通过 MCP server 形式的连接器接入外部服务，消息层参考 MCP/ACP/A2A/ANP 协议设计。AGPL 开源，无需账号，用户自选模型提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个 agent 的群组界面，头像表情即真实状态（working/waiting/stuck/asleep）
- agent 间互相委托协作，任务结果经通知与手机推送送达
- 连接器为 MCP server，可自选内置或自建，并控制各 agent 的工具权限
- 消息层设计参考 MCP、ACP、A2A、ANP 四种互操作协议

## 适用场景

- 在自有服务器上常驻运行 agent 群组处理后台任务
- 让多个 agent 协作完成网页检索、页面读取等任务
- 通过 MCP 连接器把 agent 接入自有服务

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Guaca is a group of agents you run yourself. You ask one, and they hand work to
> L17: Guaca is free and open source under the AGPL. The agents run in one host,
> L21: the model providers you choose, and no account is needed.

## 星数曲线

```mermaid
xychart-beta
    title "madebywelch/guaca 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-21", "2026-12-07"]
    y-axis "stars" 47 --> 61
    line [48, 54, 57, 58, 59, 60, 60]
```

2026-11-07 48 → 2026-12-07 60（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c76a1bfce5cc` · [字段定义](../../DATASET.md)*
