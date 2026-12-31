# ershui2500/UniRoboGui

⭐ 16 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ershui2500/UniRoboGui) · 个人维护 · 中文 README

**宇树四款机器人的 Web 调试台：遥测、建图导航与语音对话**

基于 Unitree SDK2 的 C++17 Web 服务与浏览器界面，覆盖 G1/R1/GO2/A2 四款机型：实时遥测与三维姿态、29 自由度关节调试、手掰示教录制回放、SLAM 建图与导航任务、Mid-360 点云与 D435i 相机画面。语音方面接入 ASR/TTS，并将识别结果转交大模型（内置对话或客户 OpenAI-compatible API）实现唤醒短语与角色对话。默认部署到机器人本机，也可在 Ubuntu PC 上运行；部分机型导航、语音等功能受硬件与服务状态限制。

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

- 四款机型共用一个部署脚本与 Web 工作台，按 Manifest 显示可用功能
- 29DoF 关节调试与 20 Hz 手掰示教录制/回放（G1）
- SLAM 建图、地图保存/加载与单点/多点导航任务
- ASR/TTS + OpenAI-compatible API 的语音对话链路

## 适用场景

- 在浏览器里调试宇树机器人的关节、相机和点云
- 给机器人建图并下发导航任务
- 给机器人配置语音识别和大模型对话

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L1: # 🤖 UniRoboGui — 基于 Unitree SDK2 的宇树 G1 / R1 / GO2 / A2 机器人二次开发与调试 Web GUI
> L47: 四款机型共用一个 C++17 服务 `g1_web_server`，通过 `--robot` 选择机型，共享 HTTP 和 WebSocket 接口。可通过 `/api/robot/manifest` 查看当前配置与能力状态。页面
> L63: |大模型|机器人内置对话或客户 OpenAI-compatible API，支持角色、固定问答和唤醒短语；GO2 仅支持客户文本 API，GO2 / A2 均无内置大模型|

## 星数曲线

```mermaid
xychart-beta
    title "ershui2500/UniRoboGui 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-31"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 14, 15, 16, 16]
```

2026-12-03 10 → 2026-12-31 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `153926de9d92` · [字段定义](../../DATASET.md)*
