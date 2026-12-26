# coders-farm-official/domovoi

⭐ 13 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/coders-farm-official/domovoi) · [官网](https://codersfarm.org/domovoi) · 组织维护

**自托管家庭服务器：本地语音助手、媒体与文件，可完全离线**

把用户已有的电脑变成家庭自有系统：集中管理音乐、电影、有声书、播客与文件，在各个房间和手机上播放；服务器常驻，房间内用 Raspberry Pi 卫星设备做唤醒词拾音，浏览器打开仪表盘，Android 应用随行。语音链路（Whisper 语音识别、Ollama 语言模型、文本转语音）全部本地运行；AI 聊天为可选开关，关闭后语音指令（音乐、计时器等）仍可用。通过脚本、Windows/macOS 安装包安装，插件以 zip 或 GitHub URL 上传安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唤醒词房间卫星与房间间对讲（wake word 可自训练）
- 语音识别（Whisper）、语言模型（Ollama）、TTS 全部本地运行
- 每个技能声明是否需要网络，可离线部分在断网时继续工作
- 插件系统：仪表盘内以 zip 上传或 GitHub URL 安装

## 适用场景

- 在不依赖云服务的家庭网络里用语音控制音乐、计时器和提醒
- 把 Raspberry Pi 小音箱布置到各房间做唤醒词拾音与播放
- 在旧电脑或闲置手机上搭建媒体与文件服务器
- 关闭 AI 功能后仅保留语音指令与媒体播放

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L41: When you want it, Domovoi also listens and answers: a voice in every room and
> L46: off or on later; with them off, voice commands for music, timers and the rest
> L152: - **Optional AI:** a chat that reads documents and photographed letters,

## 星数曲线

```mermaid
xychart-beta
    title "coders-farm-official/domovoi 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-26 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1c7825624cde` · [字段定义](../../DATASET.md)*
