# liampetti/fulloch

⭐ 178 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/liampetti/fulloch) · 个人维护

**全本地的家庭语音助手：语音控制智能家居与笔记检索**

以 Docker 容器形式运行的本地语音助手，默认离线工作，通过浏览器仪表盘或语音卫星设备交互。功能覆盖自然语言控制 Home Assistant 设备（灯光、门锁、窗帘、媒体等）、语音读写与语义检索 Obsidian 笔记、跨重启持久化记忆、基于自托管 SearXNG 的网络问答。内置 HassIL 快速指令路径，常见命令无需语言模型即时执行；按 GPU 容量提供 Max 到 Lite 五档模型预设。首次运行需联网下载语音模型，镜像目前仅发布 linux/amd64 CPU 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行语音识别、语言模型与语音合成，默认离线
- HassIL 快速路径处理常用多语言指令，无需等待语言模型
- 语音读写 Obsidian 库并语义检索，记忆跨重启持久化
- 通过 HACS 集成实现主动播报、定时研究与状态传感器

## 适用场景

- 语音控制家里的灯光、门锁、窗帘和媒体播放
- 对着语音卫星设备查询和管理我的 Obsidian 笔记
- 断网环境下保持家庭语音助手可用
- 让助手后台排队做深入调研并保存结果到笔记

## 场景标签

`语音 Agent` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L7: _The **Ful**ly **Loc**al **H**ome Voice Assistant, a private voice layer for your notes, your home, and the web._
> L20: - **Local processing** - speech, notes, facts, and conversation history stay on your machine unless you enable an i
> L22: - **Smart-home control** - control Home Assistant lights, locks, covers, climate, media, calendars, todos, weather,

## 星数曲线

```mermaid
xychart-beta
    title "liampetti/fulloch 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-30", "2026-12-10", "2026-12-18"]
    y-axis "stars" 174 --> 179
    line [175, 176, 177, 178, 178]
```

2026-11-19 175 → 2026-12-18 178（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `47fc24d443ef` · [字段定义](../../DATASET.md)*
