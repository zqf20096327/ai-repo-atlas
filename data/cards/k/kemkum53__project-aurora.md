# kemkum53/project-aurora

⭐ 12 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/kemkum53/project-aurora) · 个人维护

**自托管语音家庭助手：中枢大脑加设备经协议配对**

自托管的家庭语音助手，由运行在小型家用服务器（树莓派即可）的 hub 充当大脑，负责语音理解、记忆、计划与工具调度，密钥保存在 vault 中不进入语言模型。设备通过 Aurora Device Protocol 以六位码配对并经双向 TLS 连接，任何现有 MCP 服务器均可作为插件接入。含 Windows/Linux 电脑控制端（Aurora PC）、Flutter 手机应用与可自制的 ESP32-S3 语音卫星（设备端唤醒词）。界面与语音支持英语和土耳其语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- hub 记忆/计划/工具调度，密钥与语言模型隔离
- 设备协议 ADP：六位码配对 + 双向 TLS，任意 MCP 服务器可作插件
- 可自制的 ESP32-S3 语音卫星，唤醒词在设备端运行
- 语音识别可回退到 CPU，无显卡也能运行

## 适用场景

- 在家庭内网自托管一个对话式家庭助手
- 用旧电脑或树莓派控制灯、音乐、暖气等设备
- 让助手操作 Windows 电脑上的网站、应用与屏幕
- 自制带唤醒词的语音卫星音箱接入家庭网络

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A home assistant you talk to, built from one brain and any number of devices.
> L17:  understands what you say, remembers, plans, keeps secrets away from the language model, and uses the

## 星数曲线

```mermaid
xychart-beta
    title "kemkum53/project-aurora 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-25"]
    y-axis "stars" 5 --> 13
    line [6, 8, 10, 11, 12, 12]
```

2026-12-03 6 → 2026-12-25 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0e0a84f07e19` · [字段定义](../../DATASET.md)*
