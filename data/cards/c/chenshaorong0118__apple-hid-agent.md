# chenshaorong0118/apple-hid-agent

⭐ 88 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/chenshaorong0118/apple-hid-agent) · [官网](https://chenshaorong0118.github.io/apple-hid-agent/) · 个人维护 · 中文 README

**让 AI 通过 BLE HID 与 AirPlay 操控真实 iPhone/iPad**

运行于 Linux 的代理与固件方案：AirPlay 接收 iOS 画面帧，通过 ESP32-S3 以 BLE HID 模拟真实多点触控屏与 Unicode 键盘，实现对 iPhone/iPad 的触控与输入，无需安装 iOS 应用、越狱或开发者模式。提供 Web KVM 浏览器手动接管、17 个 MCP 工具供外部代理调用，可选 BlueZ+PipeWire 实现双向 HFP 通话语音。默认无需 GPU；帧过期、方向变化会阻断手势并需恢复流程。GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BLE HID 模拟真实多点触控与键盘，非 AssistiveTouch 虚拟鼠标
- 17 个 MCP 工具与 Web KVM 共享实时画面视图
- 可选 HFP 蓝牙通话音频让 AI 参与真实电话
- 默认无需 GPU，可运行于低功耗 ARM 板

## 适用场景

- 让 AI 代理直接操作真实 iPhone/iPad 上的应用
- 浏览器中手动远程接管 iOS 设备画面与输入
- 免越狱实现中文日文韩文及 emoji 直接入屏打字
- AI 自动化接听并进行语音通话操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Real N-finger touch, direct typing and optional voice calls on iPhone &amp; iPad — zero iOS app. Works with Claude 
> L41: **Lightweight by design — no GPU required.** Runs on an existing PC, laptop, mini PC, or low-power ARM board. Hosts
> L130: - **Claude Code / Codex / OpenClaw via MCP** — Point your MCP client to `uv run --no-sync hub mcp --transport stdi

## 星数曲线

```mermaid
xychart-beta
    title "chenshaorong0118/apple-hid-agent 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 94
    line [20, 62, 64, 65, 68, 69, 73, 81, 84, 85, 86, 88, 88]
```

2026-12-18 20 → 2027-01-02 88（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ac1b1109af2c` · [字段定义](../../DATASET.md)*
