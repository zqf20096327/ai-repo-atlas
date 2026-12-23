# zoompilot/jetlink

⭐ 75 · Swift · MIT · 推送 2026-12-19 · [GitHub](https://github.com/zoompilot/jetlink) · [官网](https://zoompilot.ai/jetlink) · 个人维护

**在外接计算机上运行 openpilot 大驾驶模型的推理引擎**

Jetlink 通过 USB3 将一台计算机连接到 comma 3X/4，在其上运行 openpilot 的大驾驶模型，为 comma 提供推理输出；comma 端需运行支持 Jetlink 的 openpilot 分支（zoompilot main 或 StarPilot）。支持 Jetson Orin Nano、Apple silicon Mac、带 NVIDIA/AMD/Intel GPU 的 Linux PC、iPhone/iPad（TestFlight）与 Android（实验性）。状态界面按 50 ms 预算显示每帧耗时。项目声明为实验性质，链路中断时 comma 提示 TAKE CONTROL 并保持小模型接管。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 Jetson Orin Nano/Mac/Linux PC/iOS/Android 上运行 openpilot 大驾驶模型
- comma 经 USB3 连接，Status 界面按 50 ms 帧预算显示各帧耗时
- Get 流程下载并准备模型后与 comma 建立连接
- 链路掉线或延迟时 comma 提示 TAKE CONTROL 并由小模型保持接管

## 适用场景

- 用手头带 GPU 的电脑替代 comma 内置算力来运行大驾驶模型
- 在 iPhone 或 iPad 上通过 TestFlight 试验运行 driving model
- 在 Jetson Orin Nano 上部署 openpilot 模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Run openpilot's large driving models on a computer connected to your comma.
> L7: **Jetlink is experimental.** It requires a comma running an openpilot fork

## 星数曲线

```mermaid
xychart-beta
    title "zoompilot/jetlink 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 56 --> 76
    line [57, 59, 60, 61, 62, 63, 65, 67, 69, 71, 73, 74, 75, 75]
```

2026-11-24 57 → 2026-12-23 75（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `86d23e499a27` · [字段定义](../../DATASET.md)*
