# GrinZero/super-looi

⭐ 46 · TypeScript · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/GrinZero/super-looi) · 组织维护 · 中文 README

**把手机变成可对话执行任务的桌面 AI 伴侣应用**

运行在 iOS/Android 手机上的个人 AI agent 应用：提供 72 种表情的桌面伴侣界面，支持本地“Hey LOOI”唤醒与实时语音对话，agent 可在手机上读写工作区文件、执行 shell 命令、控制智能家居（小米/Home Assistant），并可通过蓝牙连接 LOOI 底座实现转头、俯仰与灯光控制。内置 PRoot/iSH 运行的 Debian Linux 环境。模型推理与语音使用用户自己的云服务商账号，需自行配置 API key；提供预编译安装包与源码构建两种途径。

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

- 本地唤醒词与四路实时语音方案（豆包 Duplex V3/MOSS-Live/OpenAI Realtime/本地级联）
- 按 main/subagent/small 三层绑定模型并支持 fallback 策略
- 内置 Debian 13.8 Linux 环境（PRoot/iSH），预装 python3/pip/jq/curl
- 蓝牙连接 LOOI 底座，可手动或由 agent 语音/文字驱动

## 适用场景

- 在备用手机上搭建一个能语音对话的桌面 AI 伴侣
- 让 agent 代为整理笔记、跑 Python 脚本并生成报告
- 通过对话控制台灯、开关等智能家居设备
- 连接 LOOI 底座给语音助手加一个会动的身体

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
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 26 --> 47
    line [27, 28, 29, 28, 33, 35, 37, 38, 39, 40, 41, 42, 43, 44, 46, 46]
```

2026-11-26 27 → 2026-12-25 46（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b302e907eb10` · [字段定义](../../DATASET.md)*
