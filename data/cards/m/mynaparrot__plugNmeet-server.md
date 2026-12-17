# mynaparrot/plugNmeet-server

⭐ 588 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mynaparrot/plugNmeet-server) · [官网](https://www.plugnmeet.org) · 组织维护

**自托管开源视频会议服务器，内嵌实时 AI 会议代理**

以 Go 编写的自托管视频会议后端，使用 LiveKit 作为 WebRTC 媒体层，核心组件包括 server（Go）、client（React/Redux）与 recorder（MP4 录制/RTMP 推流）。功能覆盖 HD 音视频、屏幕共享、协作白板（支持 PDF/DOCX/PPTX）、共享记事本、投票、分组房间、SIP 电话接入、E2EE 加密、MP4 录制与 RTMP 推流。AI 部分包括实时语音/视觉代理（OpenAI Realtime、Gemini Live 双向音频）、主持人 AI 协作面板、实时转写与翻译、会议摘要，并可连接外部 MCP 服务器获取工具与知识。提供 PHP/JavaScript SDK 及 WordPress/Moodle/Joomla 插件，手动部署需 LiveKit、Redis、MariaDB/MySQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理作为房间内一等参会者：实时双向语音、白板绘图与视觉识别、共享笔记写入
- 支持 OpenAI Realtime 与 Google Gemini Live 原生实时音频，含即时打断
- 连接外部 MCP 服务器实现联网检索与工具调用，能力可按部署配置
- 实时转写、语音翻译与会议自动摘要，经 Artifacts API 暴露

## 适用场景

- 搭建可嵌入自有网站或应用的私有化视频会议平台
- 在线课堂中运行多组一对一 AI 口语陪练或口试分组房间
- 会议自动生成带行动项的摘要与转写档案
- 通过 SDK 与 LTI 集成到现有 LMS 或业务系统

## 场景标签

`语音 Agent` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5: Plug-N-Meet is built on **Go** for the server and LiveKit for the high-performance WebRTC media layer, and it ships 
> L33: * **Rich Collaboration Tools**: Engage users with HD audio/video, screen sharing, virtual backgrounds, a collaborat
> L84: 1. A properly configured **LiveKit** instance.

## 星数曲线

```mermaid
xychart-beta
    title "mynaparrot/plugNmeet-server 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 577 --> 589
    line [580, 579, 578, 579, 581, 582, 581, 582, 584, 585, 586, 588, 588]
```

2026-11-18 580 → 2026-12-17 588（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `88ce950de21b` · [字段定义](../../DATASET.md)*
