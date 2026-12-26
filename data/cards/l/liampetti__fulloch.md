# liampetti/fulloch

⭐ 179 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/liampetti/fulloch) · 个人维护

**全本地家庭语音助手：离线对话控制家居、笔记与搜索**

以 Docker 镜像分发的自托管语音助手，默认离线运行，语音、笔记、事实与对话历史留在本机。提供浏览器仪表盘与语音卫星两种使用方式，支持多轮上下文与唤醒词打断。通过 HassIL 快速路径让常见指令不经语言模型即时执行；复杂请求交给可配置的本地或 OpenAI 兼容端点模型。集成 Obsidian 语义笔记检索、Home Assistant 设备控制与 HACS 自动化、SearXNG 搜索摘要、Spotify 播放。按 GPU 容量提供 Max/Lite 五档模型预设，Lite 档无需 GPU。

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

- CPU/GPU 两套 Docker 镜像，五档预设按显存容量选择模型
- HassIL 快速路径：常见命令跳过语言模型即时执行
- Obsidian 仓库语音读写与语义搜索，记忆跨重启持久化
- 支持 Ollama、LM Studio 等 OpenAI 兼容端点并自动故障转移

## 适用场景

- 在家庭局域网内离线语音控制灯光、门锁、窗帘与媒体
- 通过语音对 Obsidian 笔记进行检索、追加与事实记忆
- 为 Home Assistant 配置主动播报与定时研究任务

## 场景标签

`语音 Agent` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L7: _The **Ful**ly **Loc**al **H**ome Voice Assistant, a private voice layer for your notes, your home, and the web._
> L20: - **Local processing** - speech, notes, facts, and conversation history stay on your machine unless you enable an i
> L22: - **Smart-home control** - control Home Assistant lights, locks, covers, climate, media, calendars, todos, weather,

## 星数曲线

```mermaid
xychart-beta
    title "liampetti/fulloch 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 175 --> 180
    line [176, 177, 178, 179, 179]
```

2026-11-27 176 → 2026-12-26 179（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `623c1993c9f0` · [字段定义](../../DATASET.md)*
