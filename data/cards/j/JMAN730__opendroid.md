# JMAN730/opendroid

⭐ 1,390 · Kotlin · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/JMAN730/opendroid) · [官网](https://jman730.github.io/opendroid/) · 个人维护

**安卓本地自主 AI Agent：无障碍自动化执行手机任务**

运行在 Android 手机上的自主 AI Agent 应用，基于 Kotlin/Jetpack Compose 构建。通过 Accessibility API 读取屏幕并驱动 UI 自动化，将复合指令自规划为多步骤任务并逐步执行、验证、失败重规划。支持 13 家 LLM 提供商与自动故障转移，可经 LiteRT-LM 在设备端运行本地模型，另有视觉屏幕理解、语音唤醒/听写、个人知识图谱与习惯例行检测。构建需 JDK 21 与 Android SDK 35，从源码克隆安装，首次启动需授予多项系统权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自规划执行引擎：步骤拆分、依赖跟踪、失败重规划
- 13 家 LLM 提供商接入与自动故障转移，含 Ollama 本地模型
- 经 Accessibility API 实现系统/通信/导航/支付/智能家居控制
- LiteRT-LM 设备端模型管理器与离线模型导入

## 适用场景

- 一句话完成天气查询、发消息、设闹钟等多步任务
- 完全离线场景下用本地模型驱动手机自动化
- 挖掘每日重复操作并一键生成自动化例行流程
- 用语音免手操作手机（唤醒词+语音命令）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: OpenDroid isn't just another chatbot. It's a **fully autonomous AI agent** that lives on your Android phone and act
> L118: OpenDroid supports **13 LLM providers** with automatic failover:
> L161: |🔓 **Accessibility Service**|UI automation, screen reading, app control|

## 星数曲线

```mermaid
xychart-beta
    title "JMAN730/opendroid 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1329 --> 1395
    line [1334, 1337, 1340, 1342, 1344, 1348, 1351, 1353, 1354, 1352, 1355, 1359, 1363, 1365, 1366, 1369, 1372, 1373, 1374, 1379, 1383, 1385, 1388, 1389, 1390]
```

2026-12-03 1,334 → 2027-01-01 1,390（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eed5f2f3dc67` · [字段定义](../../DATASET.md)*
