# yes999zc/home-mate

⭐ 136 · Rust · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://harness.fan) · 个人维护 · 中文 README

**给智能家居用户的纯 Rust 边缘语音助手与多网关系统**

Home Mate（小瑞）是一个纯 Rust 实现的边缘语音大脑（hm-core），可 100% 离线运行在智能音箱（Echo Dot 2、小米 LX06、斐讯 R1）、闲置 Android 设备或 NAS Docker 上，通过 Northbound Protocol v2 同时管理 Linux/ESP32-S3/Android 多种网关，支持多房间唤醒仲裁、每设备音频 EQ、Web 控制台（:8930）与 Web-OTA 升级。日常语音轮次留在边缘处理，长时任务可委派给可选的 Household Master Agent。安装需配置 LLM/ASR/TTS 服务（云 API key 或本地 OpenAI 兼容服务）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 边缘语音大脑，可在 256 MB 音箱上完全本地运行
- 单核心并发管理 Linux/ESP32-S3/Android 异构网关与多房间唤醒仲裁
- 支持 Docker Hub、R1 一键安装器、Android 双 APK 等零编译部署路径
- Web 控制台配置 LLM/ASR/TTS 并支持 Web-OTA 升级

## 适用场景

- 把闲置 Android 手机或旧音箱改成本地语音助手
- 在 NAS 上部署多房间语音中枢并接入 Home Assistant
- 为 ESP32-S3 屏幕设备添加离线语音交互

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: **Home Mate (小瑞)** is the pure-Rust successor to rui (小瑞), built around a three-layer sovereign household voice arc
> L15: - **Sovereign Edge Brain (`hm-core`)**: Runs **100% on-speaker** inside ARM64 smart speakers (Echo Dot 2, 256 MB Xi
> L44: > 2. **3 Cloud API Keys Ready (or local OpenAI-compatible services)**: After installing, you will enter **LLM** (e.

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 58 --> 143
    line [65, 77, 99, 113, 117, 124, 127, 129, 130, 131, 132, 136, 135, 136]
```

2026-11-26 65 → 2026-12-18 136（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e33f64ceb3d6` · [字段定义](../../DATASET.md)*
