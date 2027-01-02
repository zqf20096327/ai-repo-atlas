# Amarprojunior125/airwatch

⭐ 14 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Amarprojunior125/airwatch) · [官网](https://amarprojunior125.github.io/airwatch/) · 个人维护

**树莓派被动 Wi-Fi+BLE 攻击监测器，带离线 AI 控制器**

在树莓派上被动监听无线电环境的攻击监测工具：识别 deauth、evil twin、Karma、SSID/beacon flood 等 Wi-Fi 攻击帧，以及 Apple/Google/Samsung 弹窗 spam、iBeacon 克隆等 BLE 事件，结果写入 SQLite 并显示在 LCD HAT 与本地 Web 仪表盘。核心机制是离线 AI 控制器：SmolLM2-135M 经 llama.cpp 读取无线电状态并输出 STEADY/SWEEP/FOCUS/HUNT 之一控制扫描节奏，配合 SQLite 中的 Q-learning 值表按告警严重度加权学习，学习值可覆盖模型选择。仅被动接收，不发送帧、不连接网络、不存储数据载荷。模型或包缺失时自动回退到规则策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SmolLM2-135M 经 llama.cpp 离线运行，输出四种扫描控制动作
- SQLite 中的 Q-learning 表按严重度加权学习并覆盖模型决策
- Wi-Fi deauth/evil twin/Karma/洪泛与 BLE 弹窗 spam/追踪器等多类检测
- --demo 模式无需硬件即可回放攻击事件

## 适用场景

- 在树莓派上监测家庭/办公室的 Wi-Fi 攻击帧
- 检测附近的 BLE 弹窗 spam 与追踪器
- 无硬件条件下回放演示检测流程
- 研究离线小模型 + Q-learning 控制扫描的方案

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: **AI-assisted passive Wi-Fi and BLE attack watcher for Raspberry Pi + Waveshare 1.44" LCD HAT.**
> L42:  - **Local language model**: SmolLM2-135M (about 105 MB) runs on the Pi through llama.cpp. It reads the radio state

## 星数曲线

```mermaid
xychart-beta
    title "Amarprojunior125/airwatch 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 15
    line [6, 9, 12, 14, 14]
```

2026-12-24 6 → 2027-01-02 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `62248f2764bb` · [字段定义](../../DATASET.md)*
