# chenshaorong0118/apple-hid-agent

⭐ 73 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/chenshaorong0118/apple-hid-agent) · [官网](https://chenshaorong0118.github.io/apple-hid-agent/) · 个人维护 · 中文 README

**单 ESP32-S3 硬件方案：无越狱 iPhone/iPad 的 AI 操控代理**

基于一块约 $4 的 ESP32-S3，通过自研 BLE HID 报告映射（0x0D 五指绝对触控、0x10 UTF-16LE Unicode 输入）向未越狱的 iPhone/iPad 注入触控与文字，屏幕画面经 UxPlay+GStreamer 回传 Linux 主机做本地帧稳定检测，可选用 Gemini Live 或 OpenAI 视觉后端驱动自动化操作，并暴露 MCP stdio 接口供 Claude Code 等客户端接入；可选 Classic BT HFP 让主机充当免提耳机打电话。手动 Web KVM 与 MCP 设备接口无需模型 API key。目前端到端验证仅限 Linux 主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 0x0D 五指绝对触控与 0x10 UTF-16LE 中文/Emoji 原生输入，零剪贴板改动
- 无需 App、越狱或开发者模式，无自动化横幅
- MCP stdio 接入外部客户端，手动 Web KVM 无需 API key
- 可选 Classic BT HFP-HF 免提通话，PipeWire 隔离上下行音频

## 适用场景

- 在电脑上远程查看并操控 iPhone/iPad 屏幕
- 让 AI 代理代为执行设备上的多步操作（如打开设置页）
- 多语言与 Emoji 文本直接注入 iOS 备忘录等应用
- 通过蓝牙免提通道进行 AI 语音通话

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: |**Device setup**|Developer pairing, often Developer Mode and a signed test runner|Pair a pointer and configure acc
> L65: On Linux with Python 3.11+, UxPlay and GStreamer, install the lightweight MCP environment (includes uv setup if nee
> L99: Open the console on the host. Use loopback-only **Quick Setup** to set API keys and the backend without editing `.e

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `aaae569bee35` · [字段定义](../../DATASET.md)*
