# huangciallo67-dotcom/freefall-windows

⭐ 20 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/huangciallo67-dotcom/freefall-windows) · [官网](https://github.com/huangciallo67-dotcom/freefall-windows/releases/tag/v3.6.2) · 个人维护 · 中文 README

**Windows 中文语音控屏桌面 Agent，本地离线识别与 OCR 路由**

基于 walidboulanouar/freefall 深度改造的 Windows 桌面语音控屏工具：常驻 WASAPI 热麦配合 sherpa-onnx SenseVoiceSmall int8 本地离线识别，指令经盘符直达→快捷方式拼音索引→WinRT OCR+RapidOCR 三级路由后转换为键鼠操作，保留双按 Esc 急停与前台窗口保护名单等护栏。复杂任务可调度至本地 Codex CLI、Antigravity 与 DeepSeek API，并提供 freefall mcp 服务。面向希望免手操控 Windows 桌面与游戏的用户，仅支持 Windows 10/11 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 常驻热麦 + SenseVoiceSmall int8 本地离线中英识别
- 三级本地路由：盘符直达→快捷方式拼音索引→WinRT OCR/RapidOCR
- Esc×2 急停、mouse_down 必释与前台窗口保护护栏
- 三端 AI 调度（Codex CLI/Antigravity/DeepSeek API）与 MCP 服务

## 适用场景

- 免按键用中文语音操控 Windows 桌面和启动游戏
- 离线环境下进行语音输入与屏幕文字定位点击
- 通过悬浮胶囊把复杂任务调度给本地或云端 AI

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  Open-source Windows voice & screen computer-use agent built on walidboulanouar/freefall (MIT)
> L19: **Freefall Windows Edition** 是基于 `walidboulanouar/freefall` 深度改造的 **Windows 桌面端毫秒级语音控屏与多端 AI 调度工具**。
> L24: - **极速本地三级路由**：**盘符系统直达 → 本地快捷方式索引 + 别名/拼音模糊纠偏 → WinRT OCR Tier 1 + RapidOCR 兜底（含帧哈希缓存与智能双击）**，绝大多数高频动作无需等待云端视觉模型。

## 星数曲线

```mermaid
xychart-beta
    title "huangciallo67-dotcom/freefall-windows 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 12 --> 21
    line [13, 17, 19, 20]
```

2026-12-20 13 → 2026-12-25 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `dbc725b0cfb4` · [字段定义](../../DATASET.md)*
