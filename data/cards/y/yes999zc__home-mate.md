# yes999zc/home-mate

⭐ 135 · Rust · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/yes999zc/home-mate) · [官网](https://harness.fan) · 个人维护 · 中文 README

**纯 Rust 边缘语音大脑：把闲置音箱/NAS/安卓变成自托管语音助手**

纯 Rust 实现的 household 语音系统，三层架构：边缘大脑 hm-core 运行在 ARM64 音箱或安卓设备上处理唤醒、VAD 与日常对话；Northbound Protocol v2 并发管理 Linux/ESP32-S3/Android 多网关，提供会话隔离、分设备唤醒灵敏度与多房间唤醒仲裁；长时任务可异步委托给可选的 Master Agent。日常指令闭环控制 Home Assistant。LLM/ASR/TTS 需自备 API key 或本地 OpenAI 兼容服务。商用音箱适配仅供个人研究实验，不销售改装硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 边缘大脑，Silero VAD、sherpa-onnx、本地 KWS 全部在设备端运行
- 单核心并发管理 Linux/ESP32-S3/Android 异构网关并做多房间唤醒仲裁
- 支持 Echo Dot 2、小米 LX06、斐讯 R1 一键/免编译安装，Web-OTA 升级
- Vue 3 Web 控制台（:8930）配置 LLM/ASR/TTS 与管理密码

## 适用场景

- 把闲置的 R1、旧安卓或 NAS 变成不依赖云厂商的语音助手
- 用语音闭环控制 Home Assistant 里的家电
- 多房间音箱场景下做唤醒词仲裁与会话隔离
- 在 256 MB 内存的 ARM64 音箱上运行本地语音链路

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L15: - **Sovereign Edge Brain (`hm-core`)**: Runs **100% on-speaker** inside ARM64 smart speakers (Echo Dot 2, 256 MB Xi
> L16: - **Multi-Gateway Isolation (`Northbound Protocol v2`)**: A single `hm-core` concurrently manages heterogeneous Lin
> L44: > 2. **3 Cloud API Keys Ready (or local OpenAI-compatible services)**: After installing, you will enter **LLM** (e.

## 星数曲线

```mermaid
xychart-beta
    title "yes999zc/home-mate 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 58 --> 143
    line [65, 77, 99, 113, 117, 124, 127, 129, 130, 131, 132, 136, 135, 135]
```

2026-11-26 65 → 2026-12-15 135（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b2aff5c7f217` · [字段定义](../../DATASET.md)*
