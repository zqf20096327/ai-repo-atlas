# zoompilot/jetlink

⭐ 80 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zoompilot/jetlink) · [官网](https://zoompilot.ai/jetlink) · 个人维护

**在个人电脑/手机上运行 openpilot 大驾驶模型的推理客户端**

Jetlink 让用户把一台通用计算机（Jetson Orin Nano、Apple silicon Mac、Linux/Windows PC、iPhone/iPad、Android 手机）通过 USB3 电缆连接到 comma 3X/4 设备，在其上运行 openpilot 大驾驶模型。comma 端需运行支持 Jetlink 的 openpilot fork（zoompilot main 或 StarPilot）。项目自述为实验性质；链路断开或延迟时 comma 提示 TAKE CONTROL 并回退到小模型保持工作。各平台提供分平台安装指南，iOS 走 TestFlight。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Jetson Orin Nano、Mac、Linux、Windows、iOS、Android 多平台运行大驾驶模型
- 通过 USB3 连接 comma 3X/4，按 50 ms 帧预算显示每帧状态
- 链路异常时 comma 提示 TAKE CONTROL 并回退到小模型
- MIT 许可，iOS/Android 版本标注为实验性

## 适用场景

- 用 Jetson Orin Nano 或笔记本替代 comma 主机算力跑大驾驶模型
- 在 iPhone/Android 手机上通过 USB3 连接 comma 进行推理
- 对比不同平台上每帧相对 50 ms 预算的耗时

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Run openpilot's large driving models on a computer connected to your comma.
> L7: **Jetlink is experimental.** It requires a comma running an openpilot fork

## 星数曲线

```mermaid
xychart-beta
    title "zoompilot/jetlink 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 60 --> 81
    line [61, 62, 63, 65, 67, 69, 71, 73, 74, 75, 76, 77, 80, 80]
```

2026-12-03 61 → 2027-01-02 80（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `44daef3747ea` · [字段定义](../../DATASET.md)*
