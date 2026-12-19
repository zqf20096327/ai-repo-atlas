# Abhishek764/opensky

⭐ 110 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Abhishek764/opensky) · [官网](https://abhishek764.github.io/opensky/) · 个人维护

**开源桌面 agent：语音/文字指挥电脑看屏、点击、输入**

以 Python 引擎加 Electron 桌面壳实现的桌面自动化 agent：截屏发送给视觉模型，由模型决定点击、拖拽、输入等操作并叠加标注；支持语音常听与终端命令两种入口，风险操作（发送/支付/删除）需人工确认。Windows 读取 UI Automation 控件列表让模型按编号按压控件而非猜像素。通过 OpenAI 兼容 Chat Completions API 接入任意带视觉与工具调用能力的模型，也可走本地模型不出屏。需 Python 3.10+，安装包未代码签名。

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

- 屏幕截图驱动的点击/输入/标注，风险操作前等待用户 Allow 确认
- Windows 下经 UI Automation 读控件编号，模型按编号按压（9 ms/次）
- 语音经本地 NVIDIA Parakeet TDT 0.6B v3 转写，无需 API key
- 支持 Ollama/LM Studio 本地模型，截图不出机

## 适用场景

- 语音或文字让电脑代我操作系统应用
- 让 AI 指出屏幕上的按钮位置或圈选控件
- 用本地模型在隐私敏感环境下做桌面自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An open-source desktop agent that sees your screen, clicks, types, and draws on top of your apps.
> L25: OpenSky looks at your screen and does it, while you watch, steer, or take the
> L179: OpenSky talks to every provider through the OpenAI-compatible Chat Completions

## 星数曲线

```mermaid
xychart-beta
    title "Abhishek764/opensky 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 97
    line [3, 24, 64, 89]
```

2026-12-16 3 → 2026-12-19 89（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `43fe4ae10614` · [字段定义](../../DATASET.md)*
