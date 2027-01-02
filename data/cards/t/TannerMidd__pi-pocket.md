# TannerMidd/pi-pocket

⭐ 1,025 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/TannerMidd/pi-pocket) · [官网](https://tannermidd.github.io/pi-pocket/) · 个人维护

**为 Pi 编码 agent 提供移动端多人自托管 Web 界面**

基于 Pi Durable 的自托管、移动优先 Web 应用：在浏览器或手机上查看与操控本机运行的 Pi 编码 agent，Pi 在用户自己的机器与项目中运行。功能包括 SQLite 会话持久化、子代理与 Agent Teams、本地 ONNX 分类模型 Pulse Nano、接入 Discord/Slack/Telegram/Matrix 的 Relay、会话记忆与多人协作（邀请队友旁观或接管）。通过 npm 或安装包安装；另有独立的 Desktop 原生应用（alpha，自报约 97% 功能覆盖，交互场景建议用 Web 版）。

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

- Pi Durable 持久化：服务器重启后从单个 SQLite 文件恢复运行
- 本地分类模型 Pulse Nano（约 123 MB ONNX，CPU 运行，无云 API 调用）
- 多人会话：邀请队友旁观或接管，Priority 按状态分组会话
- Relay 接入 Discord/Slack/Telegram/Matrix，无需公网服务器

## 适用场景

- 在手机上查看电脑上 Pi 编码会话的 diff 与测试结果
- 邀请队友共同查看或操控同一 agent 会话
- 通过 Telegram/Discord 等向本地 Pi 会话发送消息

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Your Pi coding agent, in your pocket.**
> L5: Start a coding session on your computer, check its diff on your phone, and invite a teammate to the same conversatio
> L17: - **Durable work.** Restart the server mid-run and Pi Durable picks up where it left off from one SQLite file. Sche

## 星数曲线

```mermaid
xychart-beta
    title "TannerMidd/pi-pocket 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 919 --> 1031
    line [928, 929, 938, 944, 953, 959, 969, 971, 977, 984, 987, 988, 989, 991, 993, 996, 1004, 1006, 1007, 1008, 1010, 1013, 1018, 1022, 1022]
```

2026-12-03 928 → 2027-01-02 1,022（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bba47cea1dd5` · [字段定义](../../DATASET.md)*
