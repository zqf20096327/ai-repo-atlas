# chenshaorong0118/apple-hid-agent

⭐ 68 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/chenshaorong0118/apple-hid-agent) · 个人维护 · 中文 README

**用一块 ESP32-S3 硬件控制 iPhone/iPad 的 AI agent**

面向未越狱 iPhone/iPad 的零 App 硬件自动化方案：单块 ESP32-S3 作为 BLE HID 设备，通过自研 0x0D 五指绝对坐标多点触控报告与 0x10 UTF-16LE 原生 Unicode 注入实现输入，无需剪贴板与开发者模式；主机侧经 UxPlay+GStreamer 获取 AirPlay 画面，以 VFR 帧稳定检测（MAD≥12 阈值）决定动作时机，并可接入 Gemini Live / OpenAI+OCR 后端驱动 agent 执行任务；提供 MCP stdio 接口、Web KVM 与可选 Classic BT HFP 通话。AGPL-3.0-or-later，另可联系作者商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 0x0D 五指绝对坐标多点触控与 0x10 UTF-16LE 原生 Unicode 输入，零剪贴板改动
- VFR 帧稳定检测，MAD≥12 阈值阻止画面未稳定时的动作
- MCP stdio 接口可被 Claude Code/Codex 等客户端调用，Web KVM 无需模型 API key
- 可选 Classic BT HFP-HF 通话，PipeWire 隔离上下行音频

## 适用场景

- 在未越狱 iPhone 上用自然语言驱动 agent 操作界面完成任务
- 向设备注入多语言文本与 Emoji 而不改动剪贴板
- 低成本（约 $4 ESP32-S3）搭建 iOS 自动化硬件控制台

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Zero-app hardware AI agent for unjailbroken iPhone &amp; iPad · AirPlay + Gemini Live + MCP / Web KVM
> L19: - **Gemini Live · 6.6 MB** · One prompt checks London weather and finds the rain window. Uncut at 1× speed, with no
> L46: - **Two rates.** Local frames detect settling and screen conditions. Live drains pending messages before capture an

## 星数曲线

```mermaid
xychart-beta
    title "chenshaorong0118/apple-hid-agent 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 16 --> 72
    line [20, 62, 64, 65, 68]
```

2026-12-18 20 → 2026-12-22 68（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fae6225a6e45` · [字段定义](../../DATASET.md)*
