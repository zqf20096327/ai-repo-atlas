# YuyanYYt/AirCue

⭐ 69 · Swift · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/YuyanYYt/AirCue) · 个人维护 · 中文 README

**面向 macOS/Android 用户的实时语音视觉桌面助手**

AirCue 是运行于 macOS 14+（正式版）与 Android 11–16（预览版）的开源语音视觉助手，将实时语音与屏幕视觉结合，自主执行点击、输入、滑动、动态目标追踪与屏幕标注，支持随时语音打断。模型接入开放：可通过 OAuth 直连官方 GPT 订阅，或配置任意 OpenAI 兼容视觉模型（豆包、百炼、DeepSeek、Ollama 等），密钥仅存本机；macOS 端含本地 Rust 安全审查内核。macOS 提供安装包，Android 提供 APK，支持源码构建（Swift 5/Rust、JDK 21/Android SDK 35）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全双工语音交互，开口即冻结旧动作并支持 Esc 全局急停
- 桌面操控与透明屏幕标注组合，20Hz 移动追踪与 5 帧时间轴回溯
- 开放模型接入：GPT 订阅 OAuth 直连 + OpenAI 兼容视觉模型自由混搭
- 本地 Rust 安全审查（<1ms），凭据纯本机保存

## 适用场景

- 用语音指挥助手操作 macOS 桌面并追踪屏幕目标
- 在 Android 设备上通过无障碍服务运行语音视觉代理
- 搭配自有的 DeepSeek/Ollama 等模型凭据运行本机智能体

## 场景标签

`语音 Agent` `多模态` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  你开口说话，它看懂屏幕并替你操作
> L27: **AirCue** 将实时语音与屏幕视觉结合，自主完成点击、输入、滑动、动态目标追踪与屏幕标注协作，全程可随时开口打断。双端开放模型接入，支持官方 GPT 订阅直连与任意 OpenAI 兼容视觉模型，所有凭据仅保存在本机。
> L47: |**macOS 桌面端**（正式版）|`v0.7.1`（`main`）|macOS 14+ · Apple Silicon|Swift 5 · AppKit · Rust|GitHub Releases · 安装与配置|

## 星数曲线

```mermaid
xychart-beta
    title "YuyanYYt/AirCue 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 69
    line [27, 33, 34, 53, 55, 66, 66]
```

2026-12-25 27 → 2027-01-02 66（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8c0a7ff40904` · [字段定义](../../DATASET.md)*
