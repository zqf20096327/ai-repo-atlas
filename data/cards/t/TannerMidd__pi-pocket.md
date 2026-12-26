# TannerMidd/pi-pocket

⭐ 1,008 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/TannerMidd/pi-pocket) · [官网](https://tannermidd.github.io/pi-pocket/) · 组织维护

**手机上访问与协作管理本地 Pi 编码 agent 会话的 Web 应用**

为 Pi 编码 agent 提供移动端优先的多人文 Web 界面：会话在用户自己的机器上运行，可通过手机查看 diff、测试结果，并邀请队友共同驾驶会话。基于 Pi Durable，服务器重启后可从单个 SQLite 文件恢复；提供子代理与 Agent Teams、按需分组（Needs you/Ready to read 等）、本地 ONNX 分类模型 Pulse Nano、Discord/Slack/Telegram/Matrix 中继、记忆审批机制。需 Node.js 22.19+，Desktop 应用处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话由 Pi Durable 从单个 SQLite 文件持久化，重启可恢复
- 多人的同时驾驶/旁观，含会话优先级分组与 PiP 跟随
- 本地 ONNX 分类模型 Pulse Nano（~123 MB，无云 API 调用）
- 支持 Discord/Slack/Telegram/Matrix 中继接入与 tailscale/cloudflare 远程访问

## 适用场景

- 在电脑上启动编码会话，用手机查看 diff 和测试结果
- 邀请队友进入同一会话协作驾驶或排队追问
- 自托管场景下通过局域网/tailnet/隧道访问本机 agent
- 用 /schedule、/until、/watch 管理后台任务与 PR 监控

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Your Pi coding agent, in your pocket.**
> L5: Start a coding session on your computer, check its diff on your phone, and invite a teammate to the same conversatio
> L17: - **Durable work.** Restart the server mid-run and Pi Durable picks up where it left off from one SQLite file. Sche

## 星数曲线

```mermaid
xychart-beta
    title "TannerMidd/pi-pocket 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 891 --> 1018
    line [901, 904, 908, 918, 921, 928, 929, 938, 944, 953, 959, 969, 971, 977, 984, 987, 988, 989, 991, 993, 996, 1004, 1006, 1007, 1008, 1008]
```

2026-11-27 901 → 2026-12-26 1,008（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `57868e1839ef` · [字段定义](../../DATASET.md)*
