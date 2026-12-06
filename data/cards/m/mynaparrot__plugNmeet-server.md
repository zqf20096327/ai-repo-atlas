# mynaparrot/plugNmeet-server

⭐ 581 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/mynaparrot/plugNmeet-server) · [官网](https://www.plugnmeet.org) · 组织维护

**自托管开源视频会议平台，内置 AI 参会代理**

基于 Go 与 LiveKit 的自托管 WebRTC 视频会议服务端，提供音视频、屏幕共享、协作白板（支持 PDF/DOCX/PPTX）、共享记事本、投票、分组房间、SIP 电话拨入、MP4 录制与 RTMP 推流。AI 部分作为会议内的一等参与者存在：通过 OpenAI Realtime 与 Google Gemini Live 实现实时双向语音代理，可在白板上绘图与识读参与者内容，主持人 Co-Pilot 可读取共享记事本并管理房间，Agent 可接入外部 MCP 服务器扩展工具与知识。部署需配置 LiveKit、Redis 与 MariaDB/MySQL，提供 Docker 镜像、PHP/JavaScript SDK 及 WordPress/Moodle/Joomla 插件。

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

- AI 作为有独立身份与权限的会议参与者，支持实时双向语音与白板读写
- 支持 OpenAI Realtime 与 Google Gemini Live 的原生双向音频
- Agent 可接入外部 MCP 服务器获取工具与知识
- 提供 Simulcast/Dynacast、E2EE、SIP 拨入、录制与 RTMP 推流

## 适用场景

- 自托管搭建可嵌入自有网站的视频会议系统
- 语言练习、口语考试等一对一 AI 会话分组实验室
- 在线课堂中让 AI 代理承担虚拟教师角色
- 会议实时转写、口译翻译与自动纪要生成

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Plug-N-Meet is built on **Go** for the server and LiveKit for the high-performance WebRTC media layer, and it ships 
> L15: * **Autonomous 1-on-1 Voice & Vision Agent (Virtual Teacher / Assistant)**: Launch a dedicated AI participant that 
> L23: * **High-Performance & Scalable**: Built with Go and leveraging the power of LiveKit, ensuring a robust and lightwe

## 星数曲线

```mermaid
xychart-beta
    title "mynaparrot/plugNmeet-server 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-03", "2026-12-06"]
    y-axis "stars" 572 --> 583
    line [573, 575, 577, 579, 580, 579, 578, 579, 581, 582, 581, 581]
```

2026-11-06 573 → 2026-12-06 581（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `98bb470126c5` · [字段定义](../../DATASET.md)*
