# SimpleOpenSoftware/chronicle

⭐ 79 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/SimpleOpenSoftware/chronicle) · 组织维护

**自托管的被动记录式 AI 记忆系统：从可穿戴设备生成记忆与行动项**

自托管 AI 系统，从 OMI 等可穿戴设备及其他来源捕获音频/视频数据，生成对话与日常互动的记忆、行动项和情境洞察。包含 iOS SwiftUI 移动端应用（共享 Rust 核心）、后端服务、Web 仪表盘，可选组件覆盖说话人识别、离线 ASR、唤醒词、TTS 与屏幕捕获。通过安装脚本完成克隆、依赖安装与交互式配置向导，提供 Docker/K8s 容器部署与服务管理命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OMI / Neo 1 蓝牙可穿戴设备与手机麦克风捕获音频
- 生成记忆、行动项与情境洞察，支持记忆搜索
- 可选组件：说话人识别、离线 ASR、唤醒词、TTS、屏幕捕获
- 交互式配置向导与 ./services 服务管理命令

## 适用场景

- 自托管记录日常对话并自动生成记忆与待办
- 搭配 OMI 类可穿戴设备被动捕获语音上下文
- 管理个人对话与记忆数据的 Web 仪表盘检索

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Self-hostable AI system that captures audio/video data from OMI devices and other sources to generate memories, acti
> L31: - **Mobile app** (`mobile/`): Native iOS SwiftUI client + shared Rust core (`chronicle-mobile-core` via UniFFI) for
> L34: - **Optional services**: Speaker recognition, offline ASR, wake word, TTS, screen capture

## 星数曲线

```mermaid
xychart-beta
    title "SimpleOpenSoftware/chronicle 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 77 --> 80
    line [78, 79, 78, 79, 79]
```

2026-11-20 78 → 2026-12-19 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1b8ed4a814a1` · [字段定义](../../DATASET.md)*
