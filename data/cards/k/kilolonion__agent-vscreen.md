# kilolonion/agent-vscreen

⭐ 315 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给 AI agent 提供安卓后台虚拟屏，代操作应用不打扰主屏**

在 Android 手机上创建不可见的虚拟显示屏，供手机本机、电脑或云端的 AI agent 通过 CLI、MCP 或 HTTP 连接并操作应用（打开、点击、滑动、输入），主屏使用不受影响。悬浮小窗实时镜像执行过程，用户可随时接管或停止。权限模型按 agent 分配 token 与六行权限表，支付等高风险操作需生物识别/PIN 确认。手机端不运行任何 AI 模型。需 Android 11+ 且通过 Shizuku 或 root 授权。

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

- 虚拟显示屏上的真实后台执行：打开应用、点击、滑动、输入并逐步校验
- 模型无关：手机端不运行模型，任何支持 CLI/MCP/HTTP 的 agent 均可接入
- 悬浮窗接管/停止、ask 提问、teach 录制、handoff 密码验证等人在环控制
- 按 agent 的 token 与权限表，支持 Tailscale/SSH 私有远程与实验性公共 MCP

## 适用场景

- 让手机上的 agent 在后台屏操作应用，同时自己继续用主屏
- 从电脑或云端通过 Tailscale/SSH 远程驱动手机应用
- 为多个 Android agent（Minis、Eta、RikkaHub、Muse）统一提供操作通道

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  MCP
> L17: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L48: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 158 --> 329
    line [172, 178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309, 312, 315]
```

2026-11-26 172 → 2026-12-25 315（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4585c20456fb` · [字段定义](../../DATASET.md)*
