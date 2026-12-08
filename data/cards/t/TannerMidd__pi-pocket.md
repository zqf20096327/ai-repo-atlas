# TannerMidd/pi-pocket

⭐ 953 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/TannerMidd/pi-pocket) · [官网](https://tannermidd.github.io/pi-pocket/) · 个人维护

**让开发者用手机查看并多人协作 Pi 编码代理会话的自托管 Web 应用**

基于 Pi Durable 的移动优先 PWA，把运行在本机的 Pi 编码代理会话接入手机与桌面：支持会话中断后从单个 SQLite 文件恢复、子代理与 Agent Teams、按 Needs you 等分组的 Priority、PiP 跟踪、Discord/Slack/Telegram/Matrix 中继接入、项目记忆提案（需所有者批准）与多人协作（旁观/接管/侧聊）。会话与模型均在本机运行，不依赖云 VM。安装途径包括 npm 全局安装、桌面安装包（内含 Node.js）、Docker、Nix、Termux 等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pi Durable 持久化：重启后从单个 SQLite 文件恢复运行
- 本地分类器 Pulse Nano（~123MB ONNX，CPU，无云 API 调用）
- Relay 连接 Discord/Slack/Telegram/Matrix，无需公网服务器
- 多人会话：邀请队友旁观/接管/队列跟进/侧聊

## 适用场景

- 在电脑上发起编码会话，用手机查看 diff 与审批推送
- 邀请队友进入同一代理会话协作排障
- 通过 Telegram/Discord 在移动端接入本机会话
- 自托管管理多个后台编码任务与会话归档清理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Start a coding session on your computer, check its diff on your phone, and invite a teammate to the same conversatio
> L18: - **Agents and Priority.** Hand focused tasks to subagents, or use **Agent Teams** to start linked child sessions t
> L34: Or try `npx pi-pocket`. Choose how your devices should connect, then open the launcher's sign-in link or scan its Q

## 星数曲线

```mermaid
xychart-beta
    title "TannerMidd/pi-pocket 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 786 --> 968
    line [801, 817, 826, 833, 839, 840, 847, 855, 858, 861, 865, 866, 870, 877, 882, 896, 901, 904, 908, 918, 921, 928, 929, 938, 944, 953, 953]
```

2026-11-08 801 → 2026-12-08 953（+152）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `34f9ff7af6de` · [字段定义](../../DATASET.md)*
