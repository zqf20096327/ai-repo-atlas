# GrinZero/super-looi

⭐ 49 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/GrinZero/super-looi) · 个人维护 · 中文 README

**把手机变成有表情、可语音对话并执行任务的 AI 桌面伴侣**

运行在 iOS/Android 手机上的个人 AI agent 应用：提供 72 种声明式表情的桌面伴侣界面、前台“Hey LOOI”唤醒的实时语音，以及可在手机上读写文件、运行 shell 命令、控制智能家居设备的任务执行器。内置 PRoot/iSH 运行的 Debian 13.8 Linux 环境（预装 python3/pip/jq/curl）。文本模型与语音服务使用用户自己的云端账号；可连接 LOOI 蓝牙底座驱动转头、俯仰与灯光。提供 v0.2.17 预编译包或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 72 种声明式表情与状态响应的桌面伴侣界面
- 可切换 Doubao Duplex V3 / MOSS-Live / OpenAI Realtime / 本地级联语音（SenseVoiceSmall+LLM+TTS）
- 手机内嵌 Debian 13.8 Linux，agent 可读写文件并运行 shell 命令
- 接入 Xiaomi Home 或 Home Assistant 控制家居，蓝牙连接 LOOI 底座

## 适用场景

- 用闲置手机搭建能语音交互的桌面 AI 伴侣
- 让 agent 整理工作区文件、运行 Python 脚本并输出报告
- 通过文字或语音控制灯、开关等智能家居设备
- 连接 LOOI 底座让伴侣具备转头、俯仰等实体动作

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: Super-LOOI is a personal AI agent that runs on your phone. Warm, expressive eyes keep you company on your desk; say
> L23: |🎙️ **Wake word and live voice**|Local “Hey LOOI” detection while the app is in the foreground, with in-app switchi
> L178: The app uses **NSH (Native Shell) + TSX + Rust**. The Pi Agent Loop in QuickJS handles model calls and tool execut

## 星数曲线

```mermaid
xychart-beta
    title "GrinZero/super-looi 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 26 --> 51
    line [29, 28, 33, 35, 37, 38, 39, 40, 41, 42, 43, 44, 46, 47, 48, 49, 49]
```

2026-12-04 29 → 2027-01-02 49（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `e795d30d9112` · [字段定义](../../DATASET.md)*
