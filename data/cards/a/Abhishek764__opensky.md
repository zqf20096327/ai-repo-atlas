# Abhishek764/opensky

⭐ 134 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Abhishek764/opensky) · [官网](https://abhishek764.github.io/opensky/) · 个人维护

**开源桌面 Agent：看屏幕、听指令，替你点击输入**

开源桌面自动化 Agent：按快捷键后以语音或文字下达指令，程序截取屏幕并执行点击、拖拽、滚动、输入等操作，可用透明叠加层圈画标注屏幕元素。Windows 通过 UI Automation 读取控件列表让模型按键名操作；风险操作（发送/支付/删除）需用户确认；随时可暂停或接管鼠标。支持 Windows/macOS/Linux，模型经 OpenAI 兼容 API 接入多家云服务商或本地运行时；语音本地用 NVIDIA Parakeet 转录，无需 key。桌面端为 Electron + Python 引擎，需 Python 3.10+ 与 Node 22。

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

- 语音或文字控制，本地 Parakeet 转录无需 API key
- Windows 下通过 UI Automation 读控件，按编号按控件而非猜像素
- 风险操作（发送/支付/删除）等待用户确认，随时可暂停接管
- 支持多家云模型供应商与 Ollama/LM Studio 本地模型

## 适用场景

- 动口不动手地操作桌面应用完成日常任务
- 让 AI 代为填表、回邮件、打开设置等重复操作
- 用本地模型在隐私要求下做屏幕操作自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An open-source desktop agent that sees your screen, clicks, types, and draws on top of your apps.
> L22: OpenSky is a free, open-source take on the idea behind OpenAI's
> L179: OpenSky talks to every provider through the OpenAI-compatible Chat Completions

## 星数曲线

```mermaid
xychart-beta
    title "Abhishek764/opensky 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 143
    line [3, 24, 64, 89, 110, 115, 123, 126, 131]
```

2026-12-16 3 → 2026-12-24 131（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `93ed183fecc4` · [字段定义](../../DATASET.md)*
