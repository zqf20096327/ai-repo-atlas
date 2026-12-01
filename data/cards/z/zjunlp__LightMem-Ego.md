# zjunlp/LightMem-Ego

⭐ 133 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/zjunlp/LightMem-Ego) · [官网](https://lightmem-ego.zjukg.cn/) · 组织维护 · 中文 README

**为智能眼镜与手机用户提供可自托管的日常多模态记忆系统**

面向智能眼镜/手机的自托管多模态记忆系统：持续采集第一人称摄像头帧与麦克风音频，按当前、短期微事件、长期片段三层组织记忆，所有模态共享同一条会话时间线，回答附带带时间戳的视觉与转录证据。后端为 FastAPI 流水线，前端为 React 19 记忆工作台（浏览/编辑记忆、版本回滚、JSON/TXT 导入导出、视频上传问答），支持中英文界面；长时记忆层 M_lt 由 EM²Mem 驱动，属 ZJUNLP LightMem 项目家族，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层记忆（current/short-term/long-term）与统一会话时间线
- 每个回答附带时间戳视觉与转录证据
- Web 记忆工作台支持编辑、回滚、导入导出与视频上传问答
- docker compose 一键启动完整 Web UI 与后端流水线

## 适用场景

- 戴眼镜日常记录，随时口头提问回忆经历
- 从网页端对同一实时会话输入文字提问
- 上传一段视频离线构建记忆后回放提问
- 浏览并修正系统存储的事件记忆

## 场景标签

`Agent 记忆` `多模态` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source, self-hostable multimodal memory system for smart glasses and phones.
> L71: - 🎥 **Always-on egocentric capture** — streams first-person camera frames and microphone audio from Rokid AI Glasse
> L72: - 🧠 **Three-tier memory** — a rolling *current* memory, *short-term* micro-events, and consolidated *long-term* epi

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/LightMem-Ego 星数(近 17 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 114 --> 134
    line [116, 117, 118, 115, 121, 122, 123, 125, 126, 127, 128, 129, 130, 131, 132, 133, 133]
```

2026-10-29 116 → 2026-12-01 133（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b453d72339c4` · [字段定义](../../DATASET.md)*
