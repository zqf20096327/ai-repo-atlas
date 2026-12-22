# Manina-AI/manina

⭐ 292 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护

**用自研手机操作模型控制真实 iPhone/Android 的 CLI**

提供 CLI 与 API，通过自研 Manina-4B-Lite/HD 模型读取手机屏幕（iPhone 走 AirPlay 镜像、Android 走 H.264 视频流或截图）并执行点击、输入、滑动等操作；模型调用按次计费到 Manina 账户。可通过 skill 安装或 MCP 服务器供 Claude Code、Codex、Cursor 等 coding agent 调用，也可经 Tailscale 让远程 agent 控制本机连接的手机。支持 macOS/Linux/Windows 安装，iOS Simulator 亦可作为目标设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 4B phone-use 模型：Locate & Act 定位并操作手机屏幕
- iPhone 经 AirPlay 镜像、Android 经 scrcpy 视频流/UHID 触控接入
- 提供 /v1/locate API 返回截图元素坐标
- 以 skill 或 MCP 服务器形式接入 Claude Code、Codex、Cursor 等 agent

## 适用场景

- 让 AI agent 代为操作真实手机完成任务
- 自动化跨应用的多步骤手机操作
- 为 agent 工作台提供可共享的手机控制工具

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **AI phone use that just works.**
> L63: |**Manina&#8209;4B&#8209;Lite&#8209;1.0**|The model your tasks run on: Locate & Act for live phone steps, served by
> L225: `manina mcp` gives the same commands as MCP tools, Manina's model first: `run` a task, `find_tap` a thing describe

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 320
    line [3, 37, 62, 66, 69, 79, 81, 269, 281, 286, 287, 292]
```

2026-12-09 3 → 2026-12-22 292（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `72e63e876014` · [字段定义](../../DATASET.md)*
