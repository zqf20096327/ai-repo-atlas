# oa7779/AetherCockpit

⭐ 21 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/oa7779/AetherCockpit) · 个人维护

**AI 辅助的 Windows 系统硬件与诊断管理驾驶舱**

面向 Windows 的本地系统控制平台，将 CPU/内存/GPU/磁盘/网络/进程监控、传感器与 SMART 数据、设备/驱动/服务/事件诊断集中在统一界面。AETHER Intelligence 将系统数据接入本地语言模型与规则分析，输出状态摘要与建议；Guardian 模块按风险分级提出恢复动作并要求用户批准。提供安装版与免安装 Portable 版，另有可选的多机集中管理服务器。0.9 为公开 Beta，二进制未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 集中呈现硬件传感器、SMART/NVMe、事件与服务等系统观测数据
- 本地 Provider 接入语言模型，无中心云强制依赖
- 分析与管理分离，关键与特权操作需用户批准
- 可选 AETHER Server 管理多台已注册 Cockpit 设备

## 适用场景

- 替代在多个 Windows 管理工具间切换来查看系统状态
- 在无外网云依赖的环境下用本地模型辅助系统诊断
- 对个人或多台设备进行集中状态观测与维护

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: Die heutige Positionierung ist ausdrücklich ein Windows-Werkzeug: Modelle,
> L15: lokale Laufzeiten und Provider sind technische Bestandteile. AETHER selbst
> L16: bleibt die Produktplattform für Kontrolle und Administration.

## 星数曲线

```mermaid
xychart-beta
    title "oa7779/AetherCockpit 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-02 20 → 2027-01-01 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ede542d3030d` · [字段定义](../../DATASET.md)*
