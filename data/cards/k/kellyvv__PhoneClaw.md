# kellyvv/PhoneClaw

⭐ 1,310 · Swift · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kellyvv/PhoneClaw) · [官网](https://kellyvv.github.io/PhoneClaw/) · 个人维护 · 中文 README

**把 iPhone 变成本地 AI agent 运行时的 iOS 应用**

PhoneClaw 是面向手机与边缘设备的本地优先 AI agent 框架：在设备上通过 LiteRT 运行 Gemma 4 E2B/E4B 与 MiniCPM-V 4.6 模型，执行日历、提醒、联系人、剪贴板、健康数据、图像理解、语音等原生 iOS Skill。能力以 Markdown 文件（SKILL.md）定义，支持 LiveLand 灵动岛交互、LIVE 实时语音与摄像头识别；Web 搜索与局域网 Mac Gateway 远程推理需用户显式触发。默认零遥测、全离线路径，模型经 TestFlight 分发或 Xcode 源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 文件驱动的原生移动 Skill 系统（日历/提醒/联系人/健康等）
- 设备端模型管理：下载/暂停/切换 Gemma 4、MiniCPM-V 与语音模型
- LAN 内 Mac Gateway 可接入 Ollama、Codex CLI、Antigravity CLI 等远程推理
- LiveLand 从灵动岛/小组件触发本地 agent 任务

## 适用场景

- 在 iPhone 上用自然语言管理日程、提醒和联系人
- 离线环境下使用本地模型进行语音对话和图像问答
- 通过配对 Mac 获得更强的远程推理同时保持本地 Skill 体验

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L14: PhoneClaw is a local-first AI agent framework for phones and edge devices. It runs Gemma 4 E2B / E4B (via LiteRT) a
> L126: **Private Local Agent**: Run inference and Skill calls directly on device. Use natural language to handle Calendar
> L202: Recommended install: TestFlight. After installing, download a model in `Model Settings`, then enable the Skill per

## 星数曲线

```mermaid
xychart-beta
    title "kellyvv/PhoneClaw 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1291 --> 1311
    line [1292, 1293, 1294, 1295, 1296, 1297, 1299, 1302, 1303, 1305, 1306, 1304, 1306, 1304, 1306, 1307, 1310]
```

2026-11-19 1,292 → 2026-12-18 1,310（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8bf21cbe8dd7` · [字段定义](../../DATASET.md)*
