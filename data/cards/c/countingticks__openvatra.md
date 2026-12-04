# countingticks/openvatra

⭐ 3 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/countingticks/openvatra) · 个人维护

**Windows 本地 AI 工作台桌面应用：本地模型+聊天+编码与自动化 agent**

面向 Windows 10/11 的 Electron 桌面应用，在本机 GPU 上运行开放权重语言模型，并在其上构建工作区：自动按硬件挑选适配的 GGUF 模型、下载并以合适设置加载，对话存于本地 SQLite 数据库，无账号、无云服务、无遥测。架构分 Electron 前端与 Go 后台服务 core，经类型化 IPC/HTTP API 通信，服务在窗口关闭后保持运行。无安装包，需从源码构建；编码 agent 与自动化 agent 尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 硬件感知：加载前估算模型适配、上下文大小与 GPU 放置，运行后以实测替换
- 支持对话分支、引用回复、rewind/regenerate 与上下文压缩（/compact）
- 所有服务绑定 127.0.0.1，网络流量仅限模型下载
- Go 后台服务独立于窗口常驻，OpenAPI 生成类型化客户端

## 适用场景

- 在本地 GPU 上私密运行开源大模型进行对话
- 无需账号和云端依赖的离线 AI 工作区
- 按本机硬件自动匹配并下载合适的 GGUF 模型

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  A private AI workspace for Windows.
> L4:  Local models, chat, coding and automation agents in one desktop app. Nothing leaves your PC.
> L15: OpenVatra runs open-weight language models on your own hardware and builds a full workspace around them. It

## 星数曲线

```mermaid
xychart-beta
    title "countingticks/openvatra 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c73b5dff043e` · [字段定义](../../DATASET.md)*
