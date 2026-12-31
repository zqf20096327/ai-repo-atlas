# huangciallo67-dotcom/freefall-windows

⭐ 24 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/huangciallo67-dotcom/freefall-windows) · [官网](https://github.com/huangciallo67-dotcom/freefall-windows/releases/tag/v3.6.2) · 个人维护 · 中文 README

**Windows 本地离线语音控屏工具，免手操控桌面**

基于 walidboulanouar/freefall 改造的 Windows 桌面语音控屏与多端 AI 调度工具。核心机制：常驻热麦消除冷启动、sherpa-onnx 运行的 SenseVoiceSmall int8 本地离线中英识别、三级本地指令路由（盘符直达→快捷方式拼音索引→WinRT/RapidOCR 找字点击），高频动作零云端调用；复杂任务可调度至 Codex CLI、Antigravity 与云端 API，并提供 MCP 服务与手机局域网/Tailscale 遥控。安全机制含双按 Esc 急停、mouse_down 必释与前台窗口保护名单。提供安装包与源码两种方式，README 未提供文档链接之外的测试数据来源。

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

- SenseVoiceSmall int8 本地离线中英语音识别，本地快轨 0 Token 消耗
- 三级本地路由：盘符直达→快捷方式别名/拼音纠偏→WinRT/RapidOCR 找字点击
- 双按 Esc 急停、键鼠必释、桌面/任务栏防误关等安全护栏
- 局域网/Tailscale 手机听写遥控与 18 个 API/本机服务预设

## 适用场景

- 玩游戏时免按热键纯语音操控桌面与启动应用
- 双手占用时用语音完成点击、滚动、窗口管理等操作
- 通过手机远程向电脑发送听写指令
- 本地离线环境下的中文语音控制电脑

## 场景标签

`语音识别` `OCR` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L31: **Freefall Windows Edition** 是基于 `walidboulanouar/freefall` 深度改造的 **Windows 桌面端毫秒级语音控屏与多端 AI 调度工具**。
> L35: - **常驻热麦 + 流式斜体预览**：`WarmMicStream` 常驻 WASAPI 麦克风消除冷启动，配合 `sherpa-onnx` **SenseVoiceSmall (`int8`)** 本地离线中英识别（不抢游戏焦
> L36: - **极速本地三级路由**：**盘符系统直达 → 本地快捷方式索引 + 别名/拼音模糊纠偏 → WinRT OCR Tier 1 + RapidOCR 兜底（含帧哈希缓存与智能双击）**，绝大多数高频动作无需等待云端视觉模型。

## 星数曲线

```mermaid
xychart-beta
    title "huangciallo67-dotcom/freefall-windows 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 25
    line [13, 17, 19, 20, 21, 22, 24, 24]
```

2026-12-20 13 → 2026-12-31 24（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `1c28ab12b2bf` · [字段定义](../../DATASET.md)*
