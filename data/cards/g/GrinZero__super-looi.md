# GrinZero/super-looi

⭐ 44 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/GrinZero/super-looi) · 组织维护 · 中文 README

**把手机变成可对话、可执行任务的 AI 桌面伴侣应用**

运行在 iOS/Android 手机上的个人 AI agent 应用：72 种声明式表情的桌面伴侣界面，支持“Hey LOOI”唤醒与实时语音，文字/语音任务由手机端 agent 运行时执行，可读写文件、运行 shell 命令、控制智能家居设备，并通过蓝牙连接 LOOI 底座控制转头、俯仰与灯光。内置 Debian 13.8 Linux 环境（PRoot/iSH）。模型与语音使用用户自己的云端账户；提供 Android APK 与未签名 iOS IPA，也可从源码构建（Node.js、Rust、Xcode/Android SDK）。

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

- 72 种表情状态机与前台本地唤醒词检测
- 实时语音可选 Doubao Duplex V3、MOSS-Live、OpenAI Realtime 或本地级联方案
- provider 插件接入多家模型，按 main/subagent/small 分层绑定与回退
- 内置 Debian Linux 环境，预装 python3/pip/jq/curl

## 适用场景

- 把闲置手机摆在桌面做语音对话伴侣
- 让 agent 读写文件、跑脚本、整理笔记
- 连接小米/Home Assistant 控制家中设备
- 蓝牙连接 LOOI 底座远程操控头部与灯光

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: Super-LOOI is a personal AI agent that runs on your phone. Warm, expressive eyes keep you company on your desk; say
> L23: |🎙️ **Wake word and live voice**|Local “Hey LOOI” detection while the app is in the foreground, with in-app switchi
> L24: |🧠 **Bring your own model**|Clean install starts with custom compatible APIs; install optional provider plugins (`a

## 星数曲线

```mermaid
xychart-beta
    title "GrinZero/super-looi 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 20 --> 46
    line [22, 26, 27, 28, 29, 28, 33, 35, 37, 38, 39, 40, 41, 42, 43, 44, 44]
```

2026-11-24 22 → 2026-12-23 44（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4e41c172812f` · [字段定义](../../DATASET.md)*
