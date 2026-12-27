# huangciallo67-dotcom/freefall-windows

⭐ 22 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/huangciallo67-dotcom/freefall-windows) · [官网](https://github.com/huangciallo67-dotcom/freefall-windows/releases/tag/v3.6.2) · 个人维护 · 中文 README

**给 Windows 用户的离线语音控屏 agent：说话即可操控桌面与启动应用**

基于 walidboulanouar/freefall 改造的 Windows 桌面端语音控屏工具：常驻热麦配合 sherpa-onnx 运行 SenseVoiceSmall int8 离线中英识别，指令经三级本地路由（盘符直达、本地快捷方式索引+拼音模糊纠偏、WinRT OCR+RapidOCR 找字）执行点击、启动与窗口控制；含 VAD 防误触、双按 Esc 急停、前台窗口保护名单。复杂任务可调度至 Codex CLI/Antigravity/DeepSeek 等云端模型，并提供 freefall mcp 服务。含 SmartScreen 未签名安装包提示。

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

- SenseVoiceSmall int8 本地离线识别 + 常驻 WASAPI 热麦，本地快轨零 Token 消耗
- 三级路由：盘符直达 → 快捷方式索引/拼音纠偏 → WinRT OCR + RapidOCR 兜底
- 双按 Esc 急停、mouse_down 必释、前台窗口保护与 UIPI 提权提示等安全护栏
- 内置 18 个 API/本机服务预设，支持局域网/Tailscale 手机听写遥控

## 适用场景

- 游戏中或免手场景下用语音点击按钮、启动应用和游戏
- 本地快捷方式与盘符的语音直达打开
- 局域网或 Tailscale 下用手机键盘听写远程下发指令
- 多步口令连发（如打开应用、等待、点击开始游戏）

## 场景标签

`GUI 自动化` `语音识别` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L10:  Windows 桌面端毫秒级离线语音交互 · 常驻热麦 · 流式斜体预览 · 极速本地路由 · 安全护栏
> L11:  Open-source Windows voice & screen computer-use agent built on walidboulanouar/freefall (MIT)
> L31: **Freefall Windows Edition** 是基于 `walidboulanouar/freefall` 深度改造的 **Windows 桌面端毫秒级语音控屏与多端 AI 调度工具**。

## 星数曲线

```mermaid
xychart-beta
    title "huangciallo67-dotcom/freefall-windows 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 23
    line [13, 17, 19, 20, 21, 22]
```

2026-12-20 13 → 2026-12-27 22（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2382236dea01` · [字段定义](../../DATASET.md)*
