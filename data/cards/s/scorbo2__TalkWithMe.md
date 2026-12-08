# scorbo2/TalkWithMe

⭐ 302 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/scorbo2/TalkWithMe) · 个人维护

**本地单用户 AI 群聊应用：多人格对话配 TTS/STT**

连接本地 llama.cpp 服务器的单用户聊天 Web 应用，提供多人格群聊：可建聊天室、为房间分配人格，支持由 LLM 决定/随机/手动的发言路由。可选 TTS 播放（从引擎 capabilities 动态渲染参数）与 STT 麦克风输入，人格支持 ref.wav 参考音频做声音克隆，并提供 MCP 工具调用与持久化记忆。可 100% 本地运行、无需认证；也可通过环境变量或文件配置 API key 接入远程 LLM。以 Python/uvicorn 运行，仅 LLM 端点为必配项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多人格群聊与三种发言路由方式（LLM 决策/随机/手动）
- 基于参考音频的 TTS 声音克隆与动态 TTS 参数渲染
- 可选 MCP 工具调用与持久化记忆
- 可完全本地运行，远程 LLM 经环境变量或 llm_api_key 文件传 key

## 适用场景

- 在本地搭建多 AI 人格的群聊/圆桌对话
- 为每个聊天角色配置专属语音并朗读回复
- 通过 MCP 让聊天人格调用外部工具（抓网页、跑查询）
- 低 VRAM 环境下最小化配置运行本地聊天

## 场景标签

`聊天机器人` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L3: A local single-user chat web application that connects to a locally running **llama.cpp** server and supports **mult
> L22: - Chat with one or more AI personas in a simulated group chat
> L28: - Fully local — no internet required, no authentication. You can connect to remote LLMs with an API key if you wish

## 星数曲线

```mermaid
xychart-beta
    title "scorbo2/TalkWithMe 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 273 --> 303
    line [275, 276, 280, 281, 283, 284, 287, 288, 290, 291, 292, 296, 299, 301, 301]
```

2026-11-08 275 → 2026-12-08 301（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d1894244e105` · [字段定义](../../DATASET.md)*
