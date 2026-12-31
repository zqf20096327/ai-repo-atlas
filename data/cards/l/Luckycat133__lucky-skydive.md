# Luckycat133/lucky-skydive

⭐ 4 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Luckycat133/lucky-skydive) · [官网](https://luckycat133.github.io/lucky-skydive/) · 个人维护 · 中文 README

**macOS 本地优先的语音/视觉/屏幕操作桌面 Agent**

以 Swift/SwiftUI/AppKit/Metal 实现的 macOS 原生桌面 Agent，提供实时语音对话、屏幕窗口捕获标注与 27 个计算机操作工具的模型驱动执行。支持本地 MLX/Ollama/LM Studio、OpenRouter 免费档、Anthropic Claude 及 OpenAI Realtime/Gemini Live WebSocket 等多种模型组合，搭配 Qwen3-ASR、whisper.cpp 等 OpenAI 兼容 STT 端点。需授予屏幕录制、辅助功能与麦克风权限，采用双层安全守护与 Escape 双击急停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 窗口级捕获与 AXUIElement 绑定的零漂移点击定位
- 27 工具 CUA 操作集，无步数上限、无静默模型替换
- 非阻塞双工语音，支持任意 OpenAI 兼容 STT 端点
- 双层 SafetyGuardian：0ms 确定性规则 + 风险门控 AI 审计

## 适用场景

- 让模型按自然语言直接操作我的 macOS 应用窗口
- 本地离线运行语音助手，不上传屏幕与音频数据
- 接入自选 API key 或本地模型获得实时桌面代理

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9: An open-source, bring-your-own-key (BYOK) & local-first native macOS Swift / SwiftUI / AppKit / Metal clean-room rec
> L14: > Bring **any** multimodal model — local Apple Silicon MLX / Ollama, OpenRouter `:free`, Anthropic Claude, OpenAI-c

## 星数曲线

```mermaid
xychart-beta
    title "Luckycat133/lucky-skydive 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9cf58764a39f` · [字段定义](../../DATASET.md)*
