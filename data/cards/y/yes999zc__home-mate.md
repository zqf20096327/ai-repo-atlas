# yes999zc/home-mate

⭐ 143 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://harness.fan) · 个人维护 · 中文 README

**自托管边缘语音大脑，把旧音箱/安卓设备变成家庭语音助手**

纯 Rust 实现的家庭语音中枢（hm-core），可在 ARM64 智能音箱、斐讯 R1、闲置安卓设备或 NAS Docker 上运行；通过 Northbound Protocol v2 并发管理 Linux、ESP32-S3 与 Android 网关，提供多房间唤醒仲裁、Web 控制台（:8930）与 Home Assistant 闭环控制。语音链路需用户自行配置 LLM/ASR/TTS 云 API 或本地 OpenAI 兼容服务；日常对话留在边缘处理，长任务可异步委托给可选的家庭 Master Agent。提供多架构 Docker 镜像、预签名 APK 与一键安装脚本。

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

- 纯 Rust 边缘核心，支持 Echo Dot 2、小米 LX06、斐讯 R1、安卓设备与 ESP32-S3 多类网关
- 多房间唤醒仲裁与按硬件族的唤醒灵敏度/音频 EQ 隔离会话
- Web 控制台配置 LLM/ASR/TTS，支持云 API 或本地 OpenAI 兼容服务
- 多种零编译部署路径：Docker、一键安装器、预签名 APK

## 适用场景

- 把闲置的斐讯 R1 或安卓手机改造成离线语音助手
- 在 NAS 上部署全屋多房间语音中枢并接入 Home Assistant
- 为小米 LX06 / Echo Dot 2 刷入自托管语音固件

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: **Home Mate (小瑞)** is the pure-Rust successor to rui (小瑞), built around a three-layer sovereign household voice arc
> L15: - **Sovereign Edge Brain (`hm-core`)**: Runs **100% on-speaker** inside ARM64 smart speakers (Echo Dot 2, 256 MB Xi
> L44: > 2. **3 Cloud API Keys Ready (or local OpenAI-compatible services)**: After installing, you will enter **LLM** (e.

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 58 --> 150
    line [65, 77, 99, 113, 117, 124, 127, 129, 130, 131, 132, 136, 135, 136, 139, 140, 141, 143, 143]
```

2026-11-26 65 → 2026-12-25 143（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4f9cd3c360a7` · [字段定义](../../DATASET.md)*
