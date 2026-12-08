# yes999zc/home-mate

⭐ 132 · Rust · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://harness.fan) · 个人维护 · 中文 README

**自托管边缘语音大脑：在智能音箱上本地运行语音助手**

以 Rust 编写的家庭语音助手系统，三层结构：边缘大脑 hm-core 完全运行在音箱/安卓设备端，通过 Northbound Protocol v2 同时管理 Linux、ESP32-S3 与 Android 网关并做多房间唤醒仲裁；日常对话、问答、提醒与 Home Assistant 闭环控制在边缘完成，长时任务可委派给可选的家庭主脑 Agent。提供 Docker Hub、安卓 APK、R1 一键安装器与 LX06 脚本等多种部署方式，Web 控制台端口 8930 配置 LLM/ASR/TTS 服务。仅声明用于研究与个人实验。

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

- 边缘大脑 hm-core 100% 在音箱端运行（256 MB LX06、Echo Dot 2、安卓设备）
- 单一 hm-core 并发管理 Linux/ESP32-S3/Android 端点，含多房间唤醒仲裁与逐设备音频 EQ
- 支持 Docker 多架构部署（linux/amd64 + arm64）与 Web-OTA 升级
- 闭环控制 Home Assistant，可委派异步家庭主脑 Agent

## 适用场景

- 把闲置的斐讯 R1 或旧安卓手机改造成本地语音助手音箱
- 在 NAS 上自托管全屋语音中枢并接入 Home Assistant
- 在 ESP32-S3 屏幕设备上部署带唤醒词的语音终端

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: **Home Mate (小瑞)** is the pure-Rust successor to rui (小瑞), built around a three-layer sovereign household voice arc
> L15: - **Sovereign Edge Brain (`hm-core`)**: Runs **100% on-speaker** inside ARM64 smart speakers (Echo Dot 2, 256 MB Xi
> L44: > 2. **3 Cloud API Keys Ready (or local OpenAI-compatible services)**: After installing, you will enter **LLM** (e.

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 59 --> 138
    line [65, 77, 99, 113, 117, 124, 127, 129, 130, 131, 132, 132]
```

2026-11-26 65 → 2026-12-08 132（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `64e4ed0ec02f` · [字段定义](../../DATASET.md)*
