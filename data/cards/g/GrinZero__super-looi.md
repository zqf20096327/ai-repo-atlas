# GrinZero/super-looi

⭐ 44 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/GrinZero/super-looi) · 组织维护 · 中文 README

**把手机变成可对话、执行任务、控制家居的 AI 桌面伴侣应用**

Super-LOOI 是运行在 iOS/Android 手机上的个人 AI agent 应用：通过唤醒词与实时语音对话，以文本/语音下达任务，agent 在手机本地读写文件、运行 shell 命令；内嵌 Debian 13.8 Linux（Android 经 PRoot、iOS 经 iSH），可直连小米家居或 Home Assistant，并支持经蓝牙连接 LOOI 底座控制转动、点头与灯光。模型与语音使用用户自己的云端账号，提供 v0.2.15 预编译包，也可从源码构建（需 Node.js/Rust 等工具链）。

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

- 本地唤醒词 "Hey LOOI" 与四种实时语音通道（Doubao Duplex V3/MOSS-Live/OpenAI Realtime/本地级联）
- on-device agent：读写工作区文件、运行 shell 命令，模型按 main/subagent/small 三层绑定与回退
- 内嵌 Debian 13.8 Linux 环境（预装 python3/pip/jq/curl）
- 蓝牙连接 LOOI 底座，agent 可语音/文本操控底座动作与灯光

## 适用场景

- 在桌面用语音与手机上的 AI 伴侣对话并委派任务
- 让 agent 整理手机工作区文件、运行 Python 脚本生成报告
- 统一控制小米家居或 Home Assistant 的灯光与开关
- 通过 LOOI 底座给桌面伴侣增加转头与灯光动作

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: Super-LOOI is a personal AI agent that runs on your phone. Warm, expressive eyes keep you company on your desk; say
> L23: |🎙️ **Wake word and live voice**|Local “Hey LOOI” detection while the app is in the foreground, with in-app switchi
> L25: |🛠️ **Get work done on your phone**|The agent reads and writes workspace files, runs shell commands, and asks you q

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5d778358e36e` · [字段定义](../../DATASET.md)*
