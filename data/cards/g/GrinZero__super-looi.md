# GrinZero/super-looi

⭐ 42 · TypeScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/GrinZero/super-looi) · 组织维护 · 中文 README

**把 iOS/Android 手机变成可对话执行任务的桌面 AI 伴侣**

运行在手机端的个人 AI agent 应用：带 72 种表情的桌面伴侣形象，通过「Hey LOOI」唤醒进行实时语音对话；agent 可读写工作区文件、执行 shell 命令、联网检索、控制智能家居设备，并可通过蓝牙连接 LOOI 底座驱动转头、点头与灯光。内置 Debian 13.8 Linux 环境（PRoot/iSH），预装 python3、pip、jq、curl。模型与语音服务使用用户自有的云服务商账号；提供 v0.2.14 预构建安装包与源码构建两种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 72 种声明式表情，随状态眨眼、注视与动作
- 本地唤醒词加多路实时语音（Doubao Duplex V3 / MOSS-Live / OpenAI Realtime / SenseVoiceSmall 级联本地语音）
- 手机内嵌 Debian Linux，可运行 shell 命令与 Python 脚本
- 蓝牙连接 LOOI 底座，agent 可代为控制转头与灯光

## 适用场景

- 把闲置手机放在桌面做语音对话伴侣
- 用自然语言让它整理文件、跑 Python 分析 CSV
- 语音或文字控制小米/Home Assistant 智能家居设备
- 连接 LOOI 底座获得可转头的实体形态

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: Super-LOOI is a personal AI agent that runs on your phone. Warm, expressive eyes keep you company on your desk; say
> L12: Connect a LOOI dock to give your companion a body that can turn, tilt its head, and adjust its light. The agent and
> L23: |🎙️ **Wake word and live voice**|Local “Hey LOOI” detection while the app is in the foreground, with in-app switchi

## 星数曲线

```mermaid
xychart-beta
    title "GrinZero/super-looi 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 18 --> 44
    line [20, 21, 22, 26, 27, 28, 29, 28, 33, 35, 37, 38, 39, 40, 41, 42]
```

2026-11-20 20 → 2026-12-19 42（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `611b8d28690e` · [字段定义](../../DATASET.md)*
