# smy383/phone-agent

⭐ 3 · Kotlin · MIT · 推送 2026-12-14 · [GitHub](https://github.com/smy383/phone-agent) · 个人维护

**让 Claude Code/Codex 等 AI agent 远程查看并操控自己的 Android 手机**

由三部分组成：Android 手机端无障碍服务应用（读取屏幕元素树、点击、滑动、输入、截图）、运行在用户电脑上的 Node 中继服务器（经 Tailscale Funnel 或 Cloudflare 隧道连接手机）、以及暴露给 MCP 客户端的工具集。安装方式是向 Claude Code 或 Codex 粘贴一句话，由 agent 自行克隆仓库、安装 Node/JDK/Android SDK、构建并用用户自己的密钥签名 APK，首次需 USB 装机一次。支持硬件控制（手电筒/震动/音量等）、任务录制回放、定时任务、多手机接入和在线更新。仅支持 Android 8.0+，不支持 iPhone。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端为无障碍服务应用，经 wss 隧道连接本地中继服务器，agent 通过 MCP localhost 调用
- MCP 工具名与 mobile-mcp 相同，另含 Approve/Deny 卡片的 mobile_ask_user
- 支持任务录制回放（routine）与定时执行，屏幕变化时 AI 从中断处继续
- 无预构建 APK，应用由用户自己的 agent 构建并用用户自有密钥签名

## 适用场景

- 用一句话远程操控放在家里或店铺的手机完成任务
- 无需数据线和 adb，让 agent 跨网络操作 Android 手机
- 把成功任务保存为 routine 定时重放并接收 webhook 通知

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33:  Claude Code / Codex ──MCP──▶ relay server (your computer) ◀──wss── phone app (accessibility service)
> L41:  agent talks to it through MCP on localhost.

## 星数曲线

```mermaid
xychart-beta
    title "smy383/phone-agent 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `26b8c48eba0f` · [字段定义](../../DATASET.md)*
