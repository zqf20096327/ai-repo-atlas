# web-casa/divemakeup

⭐ 1,295 · Go · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**开源跨平台桌面 AI 教程与 Computer Use 伴侣，BYOK 接入多家模型**

100% Go 编写的桌面应用，定位为 OpenAI Skydive 的开源替代：在用户桌面上提供实时语音讲解、屏幕圈注（click-through annotation）与受控的 Computer Use 执行。支持 macOS 14+/Windows 10/11/Linux（Wayland 与 X11），默认只读（M1），写入操作需显式 opt-in 与隔离审批窗口。模型接入采用 BYOK：实时通道支持 Qwen Omni、Gemini Live、OpenAI Realtime、豆包与自定义 API，本地引擎含内置 llama-server、Ollama、LM Studio、Lemonade、oMLX；并通过 MCP 2.0 提供代理互操作。声称约 30 MB RSS、无 Electron/WebView。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时屏幕圈注与语音引导的只读桌面教程（M1）+ 可控执行（M1.5）
- BYOK 多模型接入：Qwen Omni、Gemini Live、OpenAI Realtime、豆包、Custom
- 5 后端本地引擎：内置 llama-server、Ollama、LM Studio、AMD Lemonade、oMLX
- MCP 2.0（stdio + loopback HTTP/SSE）、13 个 Ed25519 签名的只读视觉 Skills

## 适用场景

- 在没有官方 Windows/Linux 支持的平台上使用屏幕圈注式 AI 桌面教程
- 用自己的 API key 或本地模型驱动桌面 AI 助手
- 在默认只读模式下让 AI 引导操作桌面应用，需要时再授权写入

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Dive Makeup — Open-source cross-platform Skydive alternative, real-time visual desktop tutor and controllable AI Co
> L40: |**Models &amp; Pricing**|Locked to ChatGPT Pro / Business Premium|**4-Tier BYOK Model Studio + 5-Backend Local Eng
> L42: |**Default Permissions**|High-privilege desktop automation|**M1 Read-Only by Default** (zero OS write packages link

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 58 --> 1407
    line [170, 674, 987, 1167, 1295]
```

2026-12-18 170 → 2026-12-22 1,295（+1,125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `883055a05d6d` · [字段定义](../../DATASET.md)*
