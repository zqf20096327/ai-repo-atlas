# yes999zc/home-mate

⭐ 139 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://harness.fan) · 个人维护 · 中文 README

**自托管边缘语音大脑：让旧音箱/手机/ESP32 变成本地语音助手**

纯 Rust 实现的三层家庭语音架构：hm-core 边缘大脑可 100% 运行在音箱端（LX06、Echo Dot 2、斐讯 R1、闲置 Android）或以 Docker Hub 形式跑在 NAS/服务器，通过 Northbound Protocol v2 并发管理 Linux、ESP32-S3、Android 多网关，支持隔离会话、分硬件唤醒灵敏度与多房间唤醒仲裁。日常对话、问答、音乐、提醒与 Home Assistant 闭环控制在边缘完成，长任务可异步委托可选的 Household Master Agent。Web 控制台 :8930 配置 LLM/ASR/TTS，可接入云 API 或本地 OpenAI 兼容服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 边缘大脑，可在音箱端（256 MB LX06 / 512 MB Echo Dot 2）独立运行
- 单核心并发管理 Linux / ESP32-S3 / Android 多网关与多房间唤醒仲裁
- 多种零编译部署路径：R1 一键安装器、Android 双 APK、NAS Docker
- 支持云端 API Key 或本地 OpenAI 兼容 LLM/ASR/TTS 服务

## 适用场景

- 把闲置的斐讯 R1 或 Android 手机改造成本地语音助手
- 在 NAS 上自托管全屋语音中枢并闭环控制 Home Assistant
- 用 ESP32-S3 自制带屏智能音箱节点
- 在 2.4 GHz 家庭 Wi-Fi 下做多房间唤醒仲裁

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: **Home Mate (小瑞)** is the pure-Rust successor to rui (小瑞), built around a three-layer sovereign household voice arc
> L15: - **Sovereign Edge Brain (`hm-core`)**: Runs **100% on-speaker** inside ARM64 smart speakers (Echo Dot 2, 256 MB Xi
> L44: > 2. **3 Cloud API Keys Ready (or local OpenAI-compatible services)**: After installing, you will enter **LLM** (e.

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 58 --> 146
    line [65, 77, 99, 113, 117, 124, 127, 129, 130, 131, 132, 136, 135, 136, 139]
```

2026-11-26 65 → 2026-12-20 139（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5020a5208157` · [字段定义](../../DATASET.md)*
