# huangciallo67-dotcom/freefall-windows

⭐ 22 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/huangciallo67-dotcom/freefall-windows) · [官网](https://github.com/huangciallo67-dotcom/freefall-windows/releases/tag/v3.6.2) · 个人维护 · 中文 README

**Windows 语音控屏工具：本地离线识别与执行桌面操作**

基于 walidboulanouar/freefall 改造的 Windows 桌面语音交互工具：常驻热麦配合 sherpa-onnx 运行的 SenseVoiceSmall int8 模型做本地离线中英识别，指令按三级本地路由执行（盘符直达→本地快捷方式索引→WinRT/RapidOCR 找字点击），高频动作在本机完成不消耗云端额度。复杂开放任务可经悬浮胶囊调度至本地 Codex CLI 或 18 个云端 API 预设，并提供 MCP 服务与手机端局域网/Tailscale 听写遥控。安装需 Python 3.11+ 与约 165 MB 离线语音模型，未放置模型时回退 Windows 内置 System.Speech。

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

- SenseVoiceSmall int8 本地离线中英语音识别，无需云端调用
- 三级本地路由：盘符直达、本地快捷方式/拼音纠偏、WinRT+RapidOCR 找字点击
- 双按 Esc 急停、mouse_down 必释、前台窗口保护名单等安全护栏
- 18 个 API 与本机服务预设，--provider 直接切换模型

## 适用场景

- 免手操作 Windows 桌面，用语音启动应用、点击界面元素
- 玩游戏时连续语音下达多步口令（如打开游戏并点击开始）
- 局域网或 Tailscale 下用手机听写向电脑发送指令

## 场景标签

`语音识别` `OCR` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10:  Windows 桌面端毫秒级离线语音交互 · 常驻热麦 · 流式斜体预览 · 极速本地路由 · 安全护栏
> L35: - **常驻热麦 + 流式斜体预览**：`WarmMicStream` 常驻 WASAPI 麦克风消除冷启动，配合 `sherpa-onnx` **SenseVoiceSmall (`int8`)** 本地离线中英识别（不抢游戏焦
> L154: **本地快轨，0 Token 消耗**。SenseVoiceSmall 语音识别、WinRT/RapidOCR 找字点击、应用启动与窗口控制全部在本机离线执行。「打开明日方舟，等 5 秒，点击开始游戏」也能由本地队列按顺序执行。

## 星数曲线

```mermaid
xychart-beta
    title "huangciallo67-dotcom/freefall-windows 星数(近 7 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 12 --> 23
    line [13, 17, 19, 20, 21, 22, 22]
```

2026-12-20 13 → 2026-12-28 22（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f4e4616cff00` · [字段定义](../../DATASET.md)*
