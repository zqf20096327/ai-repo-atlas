# Giton22/kyllene

⭐ 625 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Giton22/kyllene) · [官网](https://kyllene.app) · 个人维护

**管理自托管 Hermes Agent 网关的 Android 客户端**

开源的 Hermes Agent Android 应用，连接用户自托管在服务器/家庭实验室/VPS 上的 Hermes dashboard 网关，无自有服务器与账号。功能覆盖流式聊天、命令审批与 sudo/密钥提示、子代理与后台进程管理、定时任务、MCP/技能开关、成本与用量统计，支持 Wear OS 与 Pebble 手表、免提语音通话、端到端加密推送与离线聊天副本。通过 GitHub release 的 APK 安装；桌面版为实验性，需 Gradle 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在手机/手表上聊天并审批 agent 命令、sudo 与密钥提示
- 管理子代理、后台进程、检查点与定时任务，控制技能/toolset/MCP 服务器
- 端到端加密推送（无需 Google 服务）与 Android Keystore 加密的离线聊天副本
- Wear OS 与 Pebble 手表支持；Linux/Windows/macOS 桌面应用从源码构建

## 适用场景

- 在 Android 手机上随时查看和指挥自己的 Hermes agent
- 通勤时用手表或语音与家用服务器上的 agent 对话
- 在网关不可达时查看本地加密的近期聊天记录

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A free, open-source Android app for Hermes Agent.**
> L22: Kyllene connects to the `hermes dashboard` you already run on a server, homelab, VPS or Tailnet, the
> L23: same way Hermes Desktop's "Remote gateway" connection does. There is no Kyllene server and no account:

## 星数曲线

```mermaid
xychart-beta
    title "Giton22/kyllene 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 284 --> 652
    line [314, 331, 345, 352, 394, 405, 414, 427, 449, 463, 474, 478, 479, 494, 504, 507, 512, 516, 522, 529, 553, 556, 573, 597, 609, 615, 622]
```

2026-11-25 314 → 2026-12-24 622（+308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c8513a796edb` · [字段定义](../../DATASET.md)*
