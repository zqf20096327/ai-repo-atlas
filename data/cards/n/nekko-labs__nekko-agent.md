# nekko-labs/nekko-agent

⭐ 23 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nekko-labs/nekko-agent) · [官网](https://nekkoagent.com) · 组织维护

**本地 AI 助手与内置模型服务器合一的开源桌面应用**

在自有电脑上运行 AI 模型的开源应用：内置 Local Model Server 可从 Hugging Face 搜索、下载并运行模型，也可连接 Ollama、LM Studio、vLLM 或在线服务（ChatGPT 订阅登录、Anthropic/OpenAI API key、OpenRouter）。提供聊天、代码编辑与逐行审阅、任务调度、子代理分工、Mermaid 图与 HTML 原型生成；同一引擎可通过 CLI、Local Web UI 或 MCP 被 Claude Code、Codex、Cursor 等客户端调用，并配有 iOS/Android 配对应用（beta）。提供 Windows/macOS/Linux 安装包、npm 与 Docker 运行方式，本地运行可离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置模型服务器从 Hugging Face 搜索、下载并运行模型
- 同一引擎支持 CLI、Local Web UI 与 MCP 接入
- Context Inspector 展示每次请求的文件、指令与 token 计数
- Privacy Shield 在文本发送到云端模型前替换敏感值

## 适用场景

- 在本机离线运行模型进行对话与编码
- 通过 MCP 让 Claude Code/Cursor 调用本地引擎
- 把重复任务交给定时调度的 agent 执行
- 在无网络环境搭建私有本地 AI

## 场景标签

`编码 Agent` `AI 助手` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L7: Run powerful AI models on your own computer, or bring in supported online providers when you want them. Chat, cowork
> L17: - **Fast local models.** Search, download and run models from Hugging Face with the built-in Local Model Server, or
> L24: - **CLI and MCP.** Drive the same engine from Claude Code, Codex, Cursor or any MCP client. Install it from npm; se

## 星数曲线

```mermaid
xychart-beta
    title "nekko-labs/nekko-agent 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-24", "2026-12-28"]
    y-axis "stars" 19 --> 24
    line [20, 21, 23, 23]
```

2026-12-05 20 → 2026-12-28 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c7f20a80fbd1` · [字段定义](../../DATASET.md)*
