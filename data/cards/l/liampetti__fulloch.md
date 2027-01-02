# liampetti/fulloch

⭐ 179 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/liampetti/fulloch) · 个人维护

**全本地家庭语音助手：语音+本地 LLM 控制家居、笔记与音乐**

以 Docker 镜像分发的本地语音助手，默认离线运行。通过浏览器仪表盘或语音卫星接收语音，本地完成识别、LLM 推理与 TTS；支持 HassIL 快速命令路径在无需语言模型的情况下执行常见家居指令。可连接 Home Assistant 控制灯光、门锁、窗帘、媒体等设备，读写并语义搜索 Obsidian 笔记，经自托管 SearXNG 获取网页答案，连接 Music Assistant 播放音乐。提供按 GPU 显存/内存分层的 5 档模型预设，并支持 HACS 集成实现状态传感器与主动播报。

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

- 语音识别、TTS、LLM、唤醒词全部本地运行，默认离线
- HassIL 快速命令路径跳过语言模型，实现即时家居控制
- 5 档硬件预设（Max/Pro/Premium/Economy/Lite），Lite 无 GPU 可运行
- Obsidian 笔记语音读写与语义搜索，记忆跨重启保留

## 适用场景

- 在本地服务器上部署不依赖云端的家用语音助手
- 用自然语言控制 Home Assistant 灯光、门锁、温控与媒体
- 通过语音管理 Obsidian 笔记并让助手记住家庭事实
- 为语音卫星设备提供本地语音处理层

## 场景标签

`语音 Agent` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L7: _The **Ful**ly **Loc**al **H**ome Voice Assistant, a private voice layer for your notes, your home, and the web._
> L9: Fulloch is a private voice assistant that runs locally, works offline by default and can connect to your Home and Mu
> L17: - **Local processing** - speech, notes, facts, and conversation history stay on your machine unless you enable an i

## 星数曲线

```mermaid
xychart-beta
    title "liampetti/fulloch 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-25", "2027-01-02"]
    y-axis "stars" 176 --> 180
    line [177, 178, 179, 179]
```

2026-12-03 177 → 2027-01-02 179（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `71ea02bbd9e0` · [字段定义](../../DATASET.md)*
