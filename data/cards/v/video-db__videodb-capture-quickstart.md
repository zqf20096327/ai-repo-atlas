# video-db/videodb-capture-quickstart

⭐ 29 · Python · ISC · 推送 2026-12-29 · [GitHub](https://github.com/video-db/videodb-capture-quickstart) · [官网](https://docs.videodb.io/pages/ingest/capture-sdks/overview) · 组织维护

**让 AI Agent 实时读取屏幕与音频的桌面采集 SDK**

VideoDB Capture SDK 是一个实时桌面采集开发工具包：桌面客户端采集屏幕、麦克风与系统音频并流式上传，云端运行转录、视觉索引、音频索引等 AI 处理，通过 Webhook 与 WebSocket 向后端返回带时间戳的结构化事件。架构上后端创建会话并铸造短时令牌，API key 不下发给客户端；开发者自行选择启用的 AI 管线。提供 Node.js 与 Python 包、快速上手示例及六个完整示例应用，桌面采集仅支持 macOS 13+、Windows x64 与 Linux x64（预览）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式采集屏幕、麦克风与系统音频，2 秒内返回结构化洞察
- 转录、场景索引、音频索引等 AI 管线由开发者自行选择触发
- 短时会话令牌机制，API key 保留在服务器端
- 提供 Node.js/Python SDK 与六个可本地运行的示例应用

## 适用场景

- 给编程 Agent 加上屏幕与语音感知能力
- 全天录屏并生成工作总结与每日回顾
- 双通道转录的实时会议助手
- 录制桌面操作流程并编译为可回放的 Agent 技能

## 场景标签

`多模态` `语音识别` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L40: A real-time desktop capture SDK that lets your AI see and hear what's happening on a user's screen.
> L42: VideoDB Capture gives AI agents eyes and ears—stream screen, mic, and system audio for real-time processing, delive
> L34: The Capture SDK below is for writing code against VideoDB yourself.

## 星数曲线

```mermaid
xychart-beta
    title "video-db/videodb-capture-quickstart 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-04 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `89417b5d62bb` · [字段定义](../../DATASET.md)*
