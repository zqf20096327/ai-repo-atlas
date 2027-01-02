# Prince-Sahani137/PalmForge

⭐ 17 · Kotlin · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Prince-Sahani137/PalmForge) · 个人维护

**把安卓手机变成个人 AI 工作台的本地优先应用**

面向 Android 8.0+ 的个人 AI 应用：通过用户自备的 API key 直连 15 家模型供应商聊天，支持本地笔记式跨会话记忆、Telegram/WhatsApp 机器人入口、设备状态面板与权限把关的手机操作。可选通过 Termux 集成 OpenCode 编码代理，实现项目文件读写、命令执行（每步需批准）、Git 操作、项目快照回滚与内置代码编辑器。无需注册账号、无中间服务器，聊天、笔记与密钥保存在手机本地。以 APK 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直连 15 家 AI 供应商的聊天，支持 Free only 模型筛选与流式输出
- OpenCode 编码代理（需 Termux）：文件编辑、命令执行逐项批准
- MCP Marketplace 接入远程工具服务器，本地校验 schema 并默认拒绝权限
- 跨会话记忆笔记、项目快照 Time Machine 与内置代码编辑器

## 适用场景

- 在手机上用免费模型随时与 AI 聊天
- 通过 Telegram/WhatsApp 机器人远程调用同一套模型与记忆
- 在手机上让 AI 代理完成小型编码项目的修改与测试
- 查看电池、内存、CPU 等手机运行状态

## 场景标签

`聊天机器人` `AI 助手` `编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L14: **PalmForge is an Android app that turns your phone into a personal AI assistant.** You can chat with an AI, save n
> L63: 2. PalmForge sends it directly to the AI provider whose **API key** you added.
> L130: - **Mode pill (Chat / Agent):** choose **Chat** for normal conversation. Choose **Agent** to let OpenCode work on 

## 星数曲线

```mermaid
xychart-beta
    title "Prince-Sahani137/PalmForge 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 18
    line [3, 4, 6, 17, 17]
```

2026-12-27 3 → 2027-01-02 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8c0a728438f0` · [字段定义](../../DATASET.md)*
