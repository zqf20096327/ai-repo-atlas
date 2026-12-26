# yang-yizhe/OpenDive

⭐ 97 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yang-yizhe/OpenDive) · 个人维护 · 中文 README

**macOS 语音操控桌面 AI 代理：本地语音级联+云端 CUA 执行**

用 Swift 6 编写的 macOS 原生桌面操作代理：本地四层全双工语音管线（Paraformer-large-zh CoreML INT8 流式 ASR、Silero VAD、Smart Turn 语义断句）加云端 computer-use 推理执行点击、输入、跨应用任务。面向 Apple Silicon 上的 macOS 14+ 用户，需自备 DeepSeek 或 OpenAI 兼容端点的 API key；音频全程本地处理，仅感知截图与指令发送到所配置端点。提供 .pkg/.zip 安装包，语音模型首次使用时下载。当前 v0.2.0 为 ad-hoc 签名、未经公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地流式 ASR + Smart Turn 语义断句，音频不出设备
- Set-of-Mark 截图 + AX 树的桌面感知与防护栏执行（幂等锁、步数限制）
- 本地快速路径处理打开应用/滚动/音量等零网络操作
- BYOK：支持 DeepSeek、OpenRouter 或任意 OpenAI 兼容端点

## 适用场景

- 用语音让 Mac 打开应用、浏览网页、跨应用完成操作
- 口述邮件阅读、总结页面等日常桌面任务
- 需要低延迟本地语音交互且音频不出本机的场景

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: OpenDive is a **100% native Swift 6 macOS desktop operator**. It combines a 4-layer full-duplex on-device voice pip
> L77: |**Cloud CUA**|Full AX summary + latest Set-of-Mark image are sent to DeepSeek. Actions stream back as NDJSON and e

## 星数曲线

```mermaid
xychart-beta
    title "yang-yizhe/OpenDive 星数(近 9 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 114
    line [14, 22, 23, 39, 61, 74, 105, 97, 97]
```

2026-12-17 14 → 2026-12-26 97（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9c7cf8c927fc` · [字段定义](../../DATASET.md)*
