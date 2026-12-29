# zejazefugob456-ctrl/lingyu

⭐ 72 · JavaScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/zejazefugob456-ctrl/lingyu) · [官网](https://github.com/zejazefugob456-ctrl/lingyu/releases/latest) · 个人维护 · 中文 README

**中英文语音+视觉控制 Windows/macOS 桌面的 AI 助手**

基于 Electron 的开源桌面 AI 助手，用户以中文或英文语音指挥其操作桌面应用、浏览器与游戏：本地 SenseVoiceSmall 零配额语音识别、声纹校验、语音打断与改道，云端 LLM 负责视觉理解与点击决策，配合 UIA 活动 DOM 预扫描与磁吸坐标修正执行点击。Windows/macOS 提供安装包与一键脚本，OTA 自动更新；基于 Opensky (MIT) 项目，本仓库以 GPL-3.0 发布。README 含大量竞品能力对比表格与挂机小游戏等附加功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SenseVoiceSmall 中文语音识别与 MFCC 声纹校验，音频不出本机
- 云端 LLM 视觉决策 + UIA 语义锚点记忆与磁吸点击修正
- 语音打断/改道、零 token 本地 OCR 点击与屏幕文字监听
- 内置 MCP 客户端，可语音调用任意 MCP server 工具

## 适用场景

- 动口不动手地操作电脑应用、浏览器和游戏
- 看广告/等待场景下让 AI 监听屏幕文字自动点击
- 用语音录制、保存并回放多步骤工作流

## 场景标签

`GUI 自动化` `AI 助手` `语音识别` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Ultra-low-latency Windows &amp; macOS AI desktop voice &amp; vision controller (v3.77.0 Flagship).
> L25: **Lingyu (灵驭)** is an independent **Windows & macOS (Apple Silicon & Intel)** open-source AI desktop assistant orig
> L27: It lets you speak naturally in Chinese or English to control your desktop, apps, browsers, and games — engineered f

## 星数曲线

```mermaid
xychart-beta
    title "zejazefugob456-ctrl/lingyu 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 64 --> 73
    line [65, 68, 70, 72, 72]
```

2026-12-23 65 → 2026-12-29 72（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `3caf7202e9c3` · [字段定义](../../DATASET.md)*
