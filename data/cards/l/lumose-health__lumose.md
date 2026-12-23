# lumose-health/lumose

⭐ 147 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/lumose-health/lumose) · [官网](https://lumose.org) · 个人维护

**为糖尿病患者提供 AI 分析的自托管糖尿病管理平台**

开源糖尿病平台，连接 CGM 与胰岛素泵实现实时血糖监测、每日 AI 简报、模式识别、对话式 AI 咨询与照护者告警，也可对接已有 Nightscout 实例叠加 AI 分析。采用 BYOAI 架构：用户自行配置 AI 提供商，本地提供商（Ollama/vLLM/llama.cpp）数据不出本地网络，云提供商则将健康数据传出。通过 Docker Compose 自托管，包含 Web 仪表盘与 REST API，支持 Android/Wear OS 伴侣应用。声明为 Alpha 软件，仅提供建议，不控制医疗设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- BYOAI 架构：可配置本地或云端 AI 提供商
- BLE 直连 Tandem/Medtronic 泵读取基础率、大剂量、IoB 等数据
- Nightscout API 集成，兼容已有生态
- Docker Compose 一键自托管，含 Web 仪表盘与 REST API

## 适用场景

- 1 型/2 型糖尿病患者自托管管理血糖与胰岛素数据
- 已有 Nightscout 的用户在不改动现有配置的情况下叠加 AI 分析
- 家属通过 Telegram/push 接收照护者告警
- 生成打印版报告供内分泌医生复诊时使用

## 场景标签

`数据分析` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Lumose: Open source diabetes platform with AI-powered analysis at its core.
> L40: Lumose is an open source diabetes platform built around AI-powered analysis. It connects directly to your CGM and i
> L60: - AI-powered daily briefs, meal analysis, and pattern recognition (BYOAI — bring your own AI key)

## 星数曲线

```mermaid
xychart-beta
    title "lumose-health/lumose 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 143 --> 148
    line [144, 145, 146, 147, 147]
```

2026-11-24 144 → 2026-12-23 147（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `63136995c0f2` · [字段定义](../../DATASET.md)*
