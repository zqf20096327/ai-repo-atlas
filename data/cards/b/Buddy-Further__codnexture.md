# Buddy-Further/codnexture

⭐ 6 · JavaScript · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/Buddy-Further/codnexture) · 个人维护

**在 Android 上运行官方 Codex app-server 的图形化编程工作台**

coxdragon 是 cccodroid 的分支，在普通 Android 应用内运行 OpenAI 官方 codex-app-server（未经修改、SHA-256 校验），通过仅监听 loopback 的本地认证网关把 JSON-RPC 事件转成聊天式工作区：线程、工具调用、文件改动、命令输出与审批卡片。登录走 ChatGPT 设备码流程，不内嵌 API key；安全模型依赖显式审批卡而非进程内沙箱，Codex 以应用 uid 运行。当前为早期 alpha，提供 APK 安装与源码构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 在 Android 应用内运行 OpenAI 官方 codex-app-server，二进制经 SHA-256 固定校验
- ChatGPT 设备码登录，无内嵌 API key
- 本地网关仅监听 loopback，逐请求 HMAC 认证，命令需显式审批
- 零遥测声明：无账号、无后端、无第三方分析 SDK

## 适用场景

- 在 Android 手机上通过聊天界面使用 Codex 编程代理
- 逐条审批代理的 shell 命令与文件改动
- 在无桌面环境下移动端管理编码任务线程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Codex on Android, with a graphical workbench.** coxdragon runs OpenAI's official
> L9: gateway, and turns its JSON-RPC events into a chat-style workspace: threads, tool calls,
> L122: Early alpha. The protocol and login path have been exercised against the official


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3805234b11bb` · [字段定义](../../DATASET.md)*
