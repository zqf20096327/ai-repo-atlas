# TecnicalBot/mobile-agent

⭐ 101 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/TecnicalBot/mobile-agent) · [官网](https://mobileagent.technicalbot.in/) · 个人维护

**在手机上本地运行的开源 AI agent 应用**

面向 Android 设备的开源 AI agent 应用，完全在手机端运行、无需外部服务器。功能包括设备端离线模型、MCP 支持、技能系统、持久记忆、多模态输入、语音转文字、直接访问手机内部存储，以及生成不依赖外部视频模型的应用并安装到主屏幕。可通过 npx mabridge 桥接连接主机侧的多种 CLI harness（OpenCode、Claude、Gemini CLI 等），经 LAN 扫码配对或 Cloudflare 隧道远程接入。应用经 GitHub Releases 以 APK 分发，需授予 Android 权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全端侧运行，无外部服务器，支持离线设备端模型
- 通过 npx mabridge 桥接连通十余种主机侧 CLI harness，扫码一键配对
- MCP 支持、技能系统与持久记忆
- 直接访问手机内部存储，按 Android 权限控制访问

## 适用场景

- 在 Android 手机上运行本地 AI agent 助手
- 将主机上的 Claude/Gemini CLI 等 harness 桥接到手机使用
- 不联网环境下使用离线端侧模型完成任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Mobile Agent is an open-source AI agent built specifically for mobile devices that runs entirely on your phone.
> L14: - Runs completely on-device

## 星数曲线

```mermaid
xychart-beta
    title "TecnicalBot/mobile-agent 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 61 --> 104
    line [64, 69, 70, 73, 74, 75, 76, 77, 78, 79, 81, 82, 86, 87, 88, 89, 90, 92, 95, 99, 100, 101, 101]
```

2026-11-08 64 → 2026-12-08 101（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `0da8e3d243f2` · [字段定义](../../DATASET.md)*
