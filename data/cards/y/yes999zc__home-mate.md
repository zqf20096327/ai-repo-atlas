# yes999zc/home-mate

⭐ 132 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://harness.fan) · 个人维护 · 中文 README

**自托管家庭语音助手：纯 Rust 边缘语音大脑，驱动多种智能音箱网关**

三层架构的家庭语音系统：hm-core 边缘大脑可 100% 运行在 ARM64 音箱（Echo Dot 2、256MB 小米 LX06）、未 root 的斐讯 R1 或备用 Android 设备上，也可在 NAS/家庭服务器以 Docker Hub 形式多房间部署；通过 Northbound Protocol v2 同时管理 Linux、ESP32-S3、Android 异构端点，支持隔离会话、按硬件家族的唤醒词灵敏度与多房间唤醒仲裁；日常语音轮次在边缘闭环（问答、音乐、提醒、Home Assistant 控制），长时任务可异步委托可选 Master Agent。提供 Vue 3 Web 控制台（:8930）配置 LLM/ASR/TTS 与可选 S2S 实时模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 边缘大脑，可在音箱本体 100% 本地运行（含 Silero VAD）
- 单一 Core 并发管理 Linux/ESP32-S3/Android 异构网关，多房间唤醒仲裁
- Docker 一条命令部署多架构 Core，Vue 3 控制台配置 LLM/ASR/TTS
- Web-OTA 升级与可选 S2S 全双工实时语音

## 适用场景

- 把闲置智能音箱改造成本地自托管语音助手
- 家庭多房间唤醒与 Home Assistant 闭环控制
- 在无 NAS 的设备（斐讯 R1/Android）上独立运行语音核心

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: **Home Mate (小瑞)** is the pure-Rust successor to rui (小瑞), built around a three-layer sovereign household voice arc
> L17: - **Household Master Brain Delegation (`Master Brain`)**: Fast everyday turns (wake, Q&A, music, stories, reminders
> L185: After your speaker or NAS Core is online at `http://<CORE_IP>:8930`, open **Services** (`http://<CORE_IP>:8930/ser

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 59 --> 138
    line [65, 77, 99, 113, 117, 124, 127, 129, 130, 131, 132]
```

2026-11-26 65 → 2026-12-07 132（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `34ab024a8b2a` · [字段定义](../../DATASET.md)*
