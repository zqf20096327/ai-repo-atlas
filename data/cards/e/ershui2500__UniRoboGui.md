# ershui2500/UniRoboGui

⭐ 16 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ershui2500/UniRoboGui) · 个人维护 · 中文 README

**面向 Unitree G1/R1/GO2/A2 的 Web 调试与二次开发工作台**

以单个 C++17 二进制 `g1_web_server` 为核心的多机器人 Web GUI 与 SDK2 工作台，通过 RobotRegistry、Manifest 与 Capability 机制按型号装配 DDS、关节、控制与设备能力。提供综合工作台、机器人状态观察、关节调试与手掰示教录制、诊断与原始数据查看、SLAM/点云与导航 UI、ASR/TTS 与大模型接入（内置或客户 OpenAI-compatible API）。通过 deploy.sh 脚本安装到机器人端（默认，功能最完整）或 Ubuntu PC（部分功能受限），需 Release 编译与 CTest 验收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一多产品二进制，按 Manifest/Capability 报告能力可用性（unsupported/disabled/unverified）
- 关节调试：上半身/全身模式、20 Hz 手掰示教录制、动作绑定遥控器组合键
- SLAM/点云/导航 UI：建图、地图保存加载、单点/多点导航
- 语音与大模型：共享 ASR、Unitree TTS、本地 Kokoro 或客户 OpenAI-compatible API

## 适用场景

- 部署 Unitree 机器人后验收状态、观察遥测与诊断故障
- 调试 29DoF 关节姿态并录制示教动作供现场复用
- 通过浏览器建图、设置导航目标并保存常用导航任务
- 接入自有 OpenAI-compatible API 实现机器人语音对话

## 场景标签

 · 领域:机器人/开发调试工具

## 证据(README 行号)

> L5: > **面向 Unitree G1 / R1 / GO2 / A2 的统一二次开发与调试平台** —— 同一套 C++17 Web 服务通过 `RobotRegistry`、Manifest、Capability 与 `--robo
> L19: - **语音与大模型能力整合**：共享 ASR、Unitree TTS、内置/客户大模型能力；G1 可使用本地 Kokoro，R1 默认只使用 Unitree 原生 TTS；GO2 使用本地 Kokoro FP32，不支持 ASR
> L124: |大模型|机器人内置对话或客户 OpenAI-compatible API，支持角色、固定问答和唤醒短语；GO2 仅客户文本 API，无语音唤醒或内置大模型|

## 星数曲线

```mermaid
xychart-beta
    title "ershui2500/UniRoboGui 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 14, 15, 16, 16]
```

2026-12-03 10 → 2026-12-26 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `1721514d70d1` · [字段定义](../../DATASET.md)*
