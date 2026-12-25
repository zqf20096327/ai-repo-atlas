# phone-harness/phone-harness

⭐ 7,833 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/phone-harness/phone-harness) · [官网](phone-harness.com) · 组织维护

**让 AI agent 操作真实手机的 CLI/MCP 工具**

phone-harness 提供统一的 helpers 接口，让 Claude Code、Codex 等 agent 通过滚动、点击、输入、读屏来控制真实手机：Mac 上走 iPhone Mirroring 加 Vision OCR，Windows/Linux 经 BetterMirroring（AirPlay+Bluetooth，实验性），Android 走 adb 与无障碍树，另提供托管云手机（含 iMessage 收发）。以 CLI 分发，也可作为 MCP 服务或 Hermes/OpenClaw 插件接入。限制包括不支持多点触控、摄像头、Face ID 流程，OCR 只识别文字不识别图标。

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

- iPhone/Android/云手机共用同一套 helpers，脚本可跨设备运行
- 支持 MCP 端点接入任意 MCP 客户端，另有 Hermes 与 OpenClaw 插件
- 云手机支持按会话新建或保留登录态，可收发 iMessage
- 无需越狱、无需 Xcode、手机端不安装任何东西

## 适用场景

- 让 coding agent 代我完成手机上的真实任务（如叫车、下单）
- 在无实体手机的机器上用云手机跑 agent 自动化
- 批量在真实 iPhone 上测试自己的 App
- 脚本化监听和读取手机短信

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Enable Claude Code, Codex, or any agent to use your real phone. The agent can
> L69: **MCP:** add `https://mcp.phone-harness.com/mcp` to any MCP client (setup). Cloud Android and iPhone only for now.
> L98: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "phone-harness/phone-harness 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5608 --> 8035
    line [5810, 5913, 6090, 6325, 6433, 6529, 6614, 6683, 6749, 6779, 6811, 6847, 7122, 7181, 7222, 7248, 7326, 7436, 7469, 7534, 7577, 7616, 7638, 7680, 7708, 7732, 7833]
```

2026-11-26 5,810 → 2026-12-25 7,833（+2,023）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cf966b5ddb52` · [字段定义](../../DATASET.md)*
