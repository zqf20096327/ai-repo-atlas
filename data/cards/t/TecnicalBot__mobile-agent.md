# TecnicalBot/mobile-agent

⭐ 113 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/TecnicalBot/mobile-agent) · [官网](https://mobileagent.technicalbot.in/) · 个人维护

**完全在 Android 手机本地运行的移动端 AI Agent 应用**

面向移动设备的开源 AI Agent，以 Android APK 形式分发，全部计算在本机完成，无需外部服务器。功能包括 MCP 支持、技能系统、持久记忆、多模态、语音转文字、直接访问手机内部存储（按 Android 权限管控）、社区插件，以及可在主屏安装的 Agent 生成应用。宣称无需视频生成模型即可生成/编辑视频，并支持完全离线运行的端侧模型。通过 npx mabridge 可连接桌面端 host harness，并经 Cloudflare 隧道远程暴露桥接。采用 MIT 许可。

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

- 完全端侧运行，无需外部服务器，支持离线端侧模型
- MCP 协议支持与技能系统、持久记忆
- 直接访问手机内部存储，按 Android 权限管控
- 通过 npx mabridge 桥接多种桌面 host harness

## 适用场景

- 在手机上离线运行个人 AI 助手
- 让 Agent 直接读写手机本地文件并生成应用
- 通过语音输入与多模态方式与 Agent 交互

## 场景标签

`AI 助手` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L3: Mobile Agent is an open-source AI agent built specifically for mobile devices that runs entirely on your phone.
> L11: - Connects with OpenCode, Antigravity, Claude, Codex, Gemini CLI, Qwen Code, Kimi Code, GitHub Copilot, Goose, Curs

## 星数曲线

```mermaid
xychart-beta
    title "TecnicalBot/mobile-agent 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 79 --> 116
    line [82, 86, 87, 88, 89, 90, 92, 95, 99, 100, 101, 102, 105, 106, 108, 109, 110, 109, 111, 112, 113, 113]
```

2026-11-24 82 → 2026-12-23 113（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b1bad0d4d5af` · [字段定义](../../DATASET.md)*
