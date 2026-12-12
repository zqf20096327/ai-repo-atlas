# MANMAY01-bug/local-llm-chat-ui

⭐ 223 · MIT · 推送 2026-12-11 · [GitHub](https://github.com/MANMAY01-bug/local-llm-chat-ui) · 个人维护

**Windows 便携 exe：本地运行 GGUF 模型并在浏览器中聊天**

单个 Windows 便携可执行文件，加载用户自备的 GGUF 模型文件，在本机 127.0.0.1 启动 HTTP 服务并将聊天界面渲染到浏览器，支持上下文长度/温度/系统提示词设置、本地持久化聊天历史、流式输出与代码高亮。无安装器、无默认模型、不联网。要求 Windows 10 22H2+/11 x64，依赖随附的 libcurl.dll 与 gup.xml 同目录存放；ARM64 不支持，CPU 推理可行但速度受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 exe 双击即用，无安装步骤、无命令行、无账号
- 仅绑定 127.0.0.1，无遥测、无 API key、无云端推理
- 支持任意 GGUF 模型文件，GPU VRAM/内存选型对照表
- 流式回复、本地持久化聊天历史与语法高亮

## 适用场景

- 在离线或隔离网络环境中与本地大模型对话
- 不想安装任何软件，快速试用已下载的 GGUF 模型
- 对会话隐私有要求，聊天数据不出本机

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L15: A **single portable Windows executable** for running GGUF language models locally. You launch it, pick a `.gguf` fi
> L42: |`llm-win1.0.exe`|✅|Main program — loads the model, starts a local HTTP server, serves the chat UI, and opens the b
> L60: - **Nothing leaves the machine.** The server binds to loopback only.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0878f38242d3` · [字段定义](../../DATASET.md)*
