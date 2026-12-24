# chenshaorong0118/apple-hid-agent

⭐ 81 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/chenshaorong0118/apple-hid-agent) · [官网](https://chenshaorong0118.github.io/apple-hid-agent/) · 个人维护 · 中文 README

**让 AI 操作真实 iPhone/iPad：多点触控、输入与语音通话**

在 Linux 主机上运行的工具：通过 AirPlay 接收 iOS 屏幕帧，经 ESP32-S3 蓝牙 HID 向真机发送多指触控与 Unicode 键盘输入，无需 iOS 应用、越狱或开发者模式。提供 Web KVM 浏览器手动接管、17 个 MCP 工具供 agent 调用，可选蓝牙 HFP 双向语音通话。要求 Python 3.11+、UxPlay 与 GStreamer，无 GPU 要求；语音通话需主机经典蓝牙音频（BlueZ + PipeWire）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 N 指多点触控与直接多语言输入（CJK/emoji，无剪贴板中转）
- 17 个 MCP 工具 + Web KVM 浏览器实时接管
- 可选蓝牙 HFP 双向 AI 语音通话
- 无需 GPU，可运行在 PC/迷你主机/ARM 板

## 适用场景

- 让 Claude Code 等 agent 直接操作 iPhone/iPad 上的应用
- 在浏览器中远程查看并手动控制 iOS 设备
- 通过语音通话让 AI 代打电话并操作屏幕

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Real N-finger touch, direct typing and optional voice calls on iPhone &amp; iPad — zero iOS app. Works with Claude 
> L118: - **Claude Code / Codex / OpenClaw via MCP** — Point your MCP client to `uv run --no-sync hub mcp --transport stdi

## 星数曲线

```mermaid
xychart-beta
    title "chenshaorong0118/apple-hid-agent 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15 --> 78
    line [20, 62, 64, 65, 68, 69, 73]
```

2026-12-18 20 → 2026-12-24 73（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `818e55cc0bea` · [字段定义](../../DATASET.md)*
