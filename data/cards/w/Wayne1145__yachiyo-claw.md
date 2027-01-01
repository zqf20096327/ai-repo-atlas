# Wayne1145/yachiyo-claw

⭐ 17 · TypeScript · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/Wayne1145/yachiyo-claw) · 组织维护 · 中文 README

**Android 端 AI 聊天与设备 Agent 应用，含端侧模型与 Live2D**

Android 优先的 AI 客户端，基于 Chatbox 上游代码继续开发：多模型对话之外提供运行于应用内的设备 Agent（Linux 沙箱、Skills、MCP、手机控制三种执行后端）、本地 RAG 知识库、端侧模型中心（LiteRT-LM 与 llama.cpp 加载 .litertlm/.gguf）、Vibe Coding 移动开发环境及 Live2D 实时语音交互。面向粘贴 API Key 即用的用户，同时为熟悉 Android 的用户开放无障碍/Shizuku/root 执行能力。当前处于早期预览阶段，GitHub Releases 提供预览 APK，设备操作需配置审批模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 设备 Agent 支持 Root/Shizuku/无障碍三种执行后端与手动审批/AI 预审/完全控制模式
- 本地模型中心搜索 Hugging Face 与 ModelScope，接入 LiteRT-LM 与 llama.cpp，支持 CPU/GPU/NPU 后端
- 本地 RAG 支持文档分块、向量检索与词法回退；PRoot 提供 Bash/Git/Python/Node 沙箱
- Live2D 实时交互支持 OpenAI Realtime GA 与 DashScope 协议、流式 TTS 与嘴型同步

## 适用场景

- 在手机上通过语音和 Live2D 角色进行多模型对话
- 让 Agent 代为操作手机完成点击、输入、应用启动等任务
- 在端侧运行 GGUF/LiteRT 模型做离线对话与本地知识库问答
- 在手机沙箱里编写并构建 Web/PWA/Capacitor APK 项目

## 场景标签

`语音 Agent` `聊天机器人` `AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L15: Yachiyo Claw 是一个 Android 优先的 AI 客户端。它在 Chatbox 的多模型对话基础上加入了直接运行于 Android 应用中的设备 Agent、Live2D 交互式对话、语音与摄像头输入、角色人格、端侧
> L62: - 显式 Agent 会话使用宿主管理的工具循环：先观察运行环境，持续调用工具并验证结果，最后通过完成或阻塞工具明确结束；普通文本不会提前终止仍可执行的任务。
> L37: - Android 原生接入 LiteRT-LM 与 llama.cpp，可分别加载 `.litertlm` 和单文件/完整分片的 `.gguf` 对话模型；接入 MediaPipe Text Embedder，可使用已下载的 `

## 星数曲线

```mermaid
xychart-beta
    title "Wayne1145/yachiyo-claw 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-15", "2026-12-22", "2027-01-01"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-03 14 → 2027-01-01 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f6ddafbe8f0f` · [字段定义](../../DATASET.md)*
