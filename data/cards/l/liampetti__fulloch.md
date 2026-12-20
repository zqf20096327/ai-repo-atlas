# liampetti/fulloch

⭐ 178 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/liampetti/fulloch) · 个人维护

**全本地家庭语音助手：语音控制家居、笔记与联网搜索**

以 Docker 容器运行在自有机器上的离线优先语音助手，通过浏览器仪表盘或语音卫星设备交互。语音识别、语音合成、对话与事实记忆均在本地处理；常见家居命令经 HassIL 本地快速路径跳过语言模型，复杂请求交给本地 LLM agent。可读写并语义检索 Obsidian 笔记、通过自托管 SearXNG 获取带来源的回答、连接 Spotify，并经 Home Assistant/HACS 控制灯具、门锁、媒体等设备。README 声明本项目由 AI 编码工具辅助开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地处理语音、笔记、事实记忆与对话历史，默认离线运行
- HassIL 快速命令路径支持多语言即时家居控制，无需等待语言模型
- Obsidian 语音读写与语义检索，记忆跨重启持久化
- 自托管 SearXNG 提供带来源摘要，支持后台深度研究队列

## 适用场景

- 在家中用自然语言控制 Home Assistant 的灯光、门锁与媒体
- 通过语音读写和检索 Obsidian 笔记
- 在本地数据不出设备的前提下使用语音助手
- 用语音卫星在多个房间进行对话与定时任务

## 场景标签

`语音 Agent` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L7: _The **Ful**ly **Loc**al **H**ome Voice Assistant, a private voice layer for your notes, your home, and the web._
> L22: - **Smart-home control** - control Home Assistant lights, locks, covers, climate, media, calendars, todos, weather,
> L20: - **Local processing** - speech, notes, facts, and conversation history stay on your machine unless you enable an i

## 星数曲线

```mermaid
xychart-beta
    title "liampetti/fulloch 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-30", "2026-12-10", "2026-12-20"]
    y-axis "stars" 175 --> 179
    line [176, 177, 178, 178]
```

2026-11-21 176 → 2026-12-20 178（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `71d801785f2b` · [字段定义](../../DATASET.md)*
