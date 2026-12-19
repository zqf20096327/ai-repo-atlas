# AyinkxLab/mybot

⭐ 19 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/AyinkxLab/mybot) · 组织维护

**Windows 上的免费开源 AI 个人助理，操作文件/Shell/浏览器**

面向 Windows 个人电脑的开源 AI 助理，通过终端 TUI、CLI、桌面窗口和本地 Web 界面运行。内置免 key 免费模型（默认走 Pollinations），一条命令接入 DeepSeek、OpenAI、OpenRouter、Groq、Ollama 等自有服务商。工具集覆盖文件读写、shell 执行、真实 Chrome 控制（Playwright）、GitHub、SMTP 邮件发送、桌面截图点击（computer use），后台守护进程按计划执行任务；提供会话持久化、/undo 文件回滚、审批门控与花费上限。部分工具（桌面控制、任务计划）仅 Windows 可用。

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

- 驱动真实 Chrome：打开页面、点击、填表，使用用户登录态
- 内置免 key 模型，/connect 接入 DeepSeek/OpenAI/OpenRouter/Groq/Ollama 等
- 后台守护进程执行定时任务与文件变更触发器，可发邮件
- 截图驱动的桌面 computer use 与本地语音转录

## 适用场景

- 让助理定时执行任务（如每 30 分钟处理 issues 并邮件汇报）
- 通过自然语言让 AI 操作浏览器完成网页操作
- 用对话方式读写文件和执行 shell 命令
- 手机通过局域网访问电脑上的 Web 聊天界面

## 场景标签

`AI 助手` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A free, open-source AI assistant for your Windows PC that actually does the work.**
> L20: - **Use your real Chrome** — opens pages, reads them, clicks and types, with your logins
> L26:  OpenAI, OpenRouter, Groq, Ollama, OpenCode or llm7's 92 free models.

## 星数曲线

```mermaid
xychart-beta
    title "AyinkxLab/mybot 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-14 19 → 2026-12-19 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `124c88dbe51e` · [字段定义](../../DATASET.md)*
