# TannerMidd/pi-pocket

⭐ 1,004 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/TannerMidd/pi-pocket) · [官网](https://tannermidd.github.io/pi-pocket/) · 个人维护

**Pi 编程 agent 的移动优先多人 Web 应用**

为 Pi 编程 agent 提供移动优先的多用户 Web 界面：编码会话在用户自己的机器上运行，手机可查看 diff、队友可受邀旁观或接管同一会话。基于 Pi Durable 与单 SQLite 文件实现中断恢复，支持子代理与联动子会话、本地 ONNX 分类模型（Pulse Nano，可换云端模型）、Discord/Slack/Telegram/Matrix 中继接入、项目记忆审批、浏览器预览与主题。提供 npm 全局安装、桌面安装包、Docker/Nix/Termux 等多种部署方式；桌面版处于 alpha 阶段。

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

- Pi Durable 从单个 SQLite 文件恢复中断的会话
- 多人协作：邀请队友旁观、轮流驾驶、侧聊 Pi 不可见
- 本地 ONNX 分类模型 Pulse Nano（~123 MB，CPU 运行，无云端 API 调用）
- 接入 Discord/Slack/Telegram/Matrix 中继，无需公网服务器

## 适用场景

- 电脑上启动编码会话，手机上查看进度与 diff
- 与队友共同观察或接管同一 Pi 会话
- 自托管环境下通过即时通讯工具远程指挥编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Your Pi coding agent, in your pocket.**
> L5: Start a coding session on your computer, check its diff on your phone, and invite a teammate to the same conversatio

## 星数曲线

```mermaid
xychart-beta
    title "TannerMidd/pi-pocket 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 865 --> 1016
    line [877, 882, 896, 901, 904, 908, 918, 921, 928, 929, 938, 944, 953, 959, 969, 971, 977, 984, 987, 988, 989, 991, 993, 996, 1004]
```

2026-11-23 877 → 2026-12-22 1,004（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6160c7f7a79c` · [字段定义](../../DATASET.md)*
