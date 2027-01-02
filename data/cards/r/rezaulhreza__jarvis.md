# rezaulhreza/jarvis

⭐ 29 · Python · 推送 2026-12-29 · [GitHub](https://github.com/rezaulhreza/jarvis) · 个人维护

**本地优先的桌面 AI Agent，网页/终端/桌面三端可用**

运行在用户自己电脑上的单一 AI Agent，可做网络研究、处理文件与自有文档、写代码并记忆学到的内容；开启相应功能后可操作 Chrome 浏览器、使用屏幕与鼠标键盘、进行本地语音对话，并可接入 Gmail、日历、Google Workspace 与 Telegram。模型来源三种：本地模型（无需密钥）、已有 Claude/ChatGPT 订阅登录、或 API 密钥；聊天、笔记与设置以明文文件保存在本地磁盘。权限分 auto/bypass 两档，auto 模式下工作目录外的写入与敏感文件修改会先询问。提供终端 UI、Web UI 与桌面应用三种入口，共享会话与设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端/Web/桌面三种界面共享聊天与设置
- 本地模型无需密钥，自动发现 Ollama/LM Studio/llama.cpp 及任意 OpenAI 兼容服务器
- auto/bypass 权限模式，工作目录外写入前询问
- 支持技能、连接器、MCP 服务器、Hooks 扩展，无需写代码

## 适用场景

- 在本机上用本地模型跑一个读写文件、执行命令的 Agent
- 用已有的 Claude 或 ChatGPT 订阅驱动桌面助手
- 让 Agent 操作浏览器、屏幕和语音完成日常任务
- 通过 Telegram 在手机上访问家中的 Agent

## 场景标签

`AI 助手` `GUI 自动化` `语音 Agent` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L3:  One AI agent on your own computer, for whatever you want done.
> L55: Local models need no key and no account. Start Ollama, LM Studio or llama.cpp, load a model, and Jarvis finds it. A
> L43: jarvis              # terminal UI

## 星数曲线

```mermaid
xychart-beta
    title "rezaulhreza/jarvis 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-12-04 28 → 2027-01-02 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `07d0ec62ad84` · [字段定义](../../DATASET.md)*
