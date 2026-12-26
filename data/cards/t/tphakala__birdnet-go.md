# tphakala/birdnet-go

⭐ 2,559 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/tphakala/birdnet-go) · 个人维护

**自托管 24/7 声景监测器：本地识别鸟、蝙蝠等野生动物声音**

以 Go 编写的常驻声学分析服务：持续读取本地声卡或 RTSP 网络音频流，用 BirdNET、Google Perch、BattyBirdNET/BSG-BAT 等模型在本地推理识别物种，并在 Web 仪表盘展示检出、频谱图与音频片段。支持多模型并行与跨模型共识过滤、误报过滤规则、40+ 语言的物种名与 PWA 界面；可路由告警到 Discord/Telegram/MQTT（Home Assistant）等目标。以单静态二进制或多架构 Docker 镜像分发，可在树莓派 4 上运行。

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

- 多模型并行推理：BirdNET v2.4/BirdNET+/Perch v2/蝙蝠模型，可配置跨模型共识
- 应用内模型画廊，从 Web UI 安装音频分类器，支持自定义分类器
- 告警规则引擎对接 Discord/Slack/Telegram/MQTT/Home Assistant/BirdWeather 等
- 内置 SQLite/MySQL 存储、eBird 分类学数据、自动备份与系统健康诊断

## 适用场景

- 在树莓派或家庭服务器上 24/7 监测后院鸟类活动
- 通过 RTSP 流同时分析多路麦克风的鸟与蝙蝠声音
- 把物种检出推送到 Home Assistant 或 Telegram 做告警
- 回顾检出记录并导出音频片段做生物声学观察

## 场景标签

 · 领域:生物声学/生态监测

## 证据(README 行号)

> L34: **24/7 self-hosted AI sound monitor for birds, bats, and other wildlife.**
> L36: BirdNET-Go listens continuously to local microphones or network audio streams, identifies species locally using Bir
> L124: - Single static binary with the BirdNET v2.4 model embedded

## 星数曲线

```mermaid
xychart-beta
    title "tphakala/birdnet-go 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2473 --> 2566
    line [2480, 2481, 2485, 2489, 2494, 2497, 2498, 2503, 2508, 2510, 2511, 2523, 2525, 2526, 2528, 2529, 2532, 2531, 2535, 2536, 2539, 2548, 2551, 2552, 2555, 2559]
```

2026-11-27 2,480 → 2026-12-26 2,559（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7502533c66f0` · [字段定义](../../DATASET.md)*
