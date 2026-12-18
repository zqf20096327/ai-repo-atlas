# Abhishek764/opensky

⭐ 64 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Abhishek764/opensky) · [官网](https://abhishek764.github.io/opensky/) · 个人维护

**开源桌面 agent：语音或文字指令让电脑看屏并执行操作**

以 Python 引擎加 Electron 桌面壳构成的桌面 agent：用户按快捷键说出或输入指令，程序截图给视觉模型，模型决定点击、键入、滚动等操作并执行，透明覆盖层可圈注指向屏幕元素。Windows 上通过 UI Automation 读取控件列表供模型按编号按下；发送/删除/支付类操作需用户确认；常用指令（滚动、缩放、音量等）跳过模型直接执行。支持多云厂商与本地模型（Ollama/LM Studio），语音经本地 Parakeet 模型转文字。macOS 需从源码构建，Linux 以终端方式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截屏+视觉模型驱动的点击/键入/滚动操作，用户可随时接管
- 本地语音转文字（Parakeet TDT 0.6B v3），无需 API key
- 12 个模型 provider 配置入口，统一走 OpenAI 兼容 API，另支持 Ollama/LM Studio 本地模型
- 风险操作（发送/支付/删除）强制等待用户确认

## 适用场景

- 语音或文字指挥电脑打开设置、回复邮件、整理笔记
- 给不熟悉操作的用户指出屏幕上按钮的位置
- 配合本地视觉模型在不出屏数据的前提下自动化桌面操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An open-source desktop agent that sees your screen, clicks, types, and draws on top of your apps.
> L24: turns words into actions. Press a shortcut, say or type what you want, and
> L179: OpenSky talks to every provider through the OpenAI-compatible Chat Completions

## 星数曲线

```mermaid
xychart-beta
    title "Abhishek764/opensky 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 70
    line [3, 24, 64]
```

2026-12-16 3 → 2026-12-18 64（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fb94cddc5846` · [字段定义](../../DATASET.md)*
