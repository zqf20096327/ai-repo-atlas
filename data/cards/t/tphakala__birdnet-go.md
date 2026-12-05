# tphakala/birdnet-go

⭐ 2,503 · Go · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/tphakala/birdnet-go) · 个人维护

**树莓派可跑的 24/7 自托管鸟声与野生动物 AI 识别监测器**

以 Go 编写的实时声景分析器，持续监听本地声卡或 RTSP 网络音频流，在本地用 BirdNET、Google Perch v2、BattyBirdNET 等多个模型并行识别鸟类、蝙蝠及其他动物物种，并在 Web 仪表板展示检测记录、频谱图与音频片段。提供应用内模型画廊免重编译安装模型、跨模型共识过滤、误报过滤规则，以及向 Discord/Telegram/MQTT/Home Assistant/BirdWeather 等的通知集成。支持 Linux/Windows/macOS，Docker 多架构镜像与预编译二进制发布，官方许可为 CC BY-NC-SA 4.0（非商业）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型本地推理：BirdNET v2.4/v3.0、Google Perch v2、BattyBirdNET、BSG-BAT，可并行运行并要求跨模型共识
- Web UI 内置模型画廊，免重新编译即可安装模型
- 纯 Go 实现音频编解码与频谱渲染（SoX 非必需），支持最高 384 kHz 超声采样
- 告警规则引擎与 Discord/Slack/Telegram/MQTT(Home Assistant 自动发现)/BirdWeather 等多目标集成

## 适用场景

- 在树莓派或家庭服务器上 24/7 监测花园或喂鸟器的鸟类物种
- 部署多路 RTSP 音源并按区域模型检测蝙蝠等野生动物
- 将检测推送到 Home Assistant 或 BirdWeather 做智能家居联动与数据分享

## 场景标签

 · 领域:生态监测/生物声学

## 证据(README 行号)

> L34: **24/7 self-hosted AI sound monitor for birds, bats, and other wildlife.**
> L36: BirdNET-Go listens continuously to local microphones or network audio streams, identifies species locally using Bir

## 星数曲线

```mermaid
xychart-beta
    title "tphakala/birdnet-go 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2335 --> 2518
    line [2385, 2350, 2411, 2423, 2430, 2437, 2440, 2446, 2452, 2460, 2464, 2466, 2468, 2470, 2471, 2478, 2480, 2481, 2485, 2489, 2494, 2497, 2498, 2503]
```

2026-11-02 2,385 → 2026-12-05 2,503（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d5e299770e9d` · [字段定义](../../DATASET.md)*
