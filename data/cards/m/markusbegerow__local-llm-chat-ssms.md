# markusbegerow/local-llm-chat-ssms

⭐ 16 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/markusbegerow/local-llm-chat-ssms) · 个人维护

**面向 SSMS 用户的本地 LLM 聊天扩展插件**

SQL Server Management Studio 的 VSIX 扩展，在 IDE 内提供本地 LLM 聊天窗口：支持 Ollama、LM Studio、OpenAI 兼容端点与自定义 API 四类 provider，可配置模型名、温度、max tokens、超时与系统提示词。内置斜杠命令读取 SQL 文件、列出目录、glob 搜索、写入文件，历史记录在会话内保持。需 SSMS 19.0+ 与 .NET Framework 4.7.2+，64 位架构运行。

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

- SSMS 原生集成聊天窗口（View → Other Windows），Ctrl+Enter 发送
- 四类 provider 接入：Ollama、LM Studio、OpenAI 兼容、自定义 API
- 斜杠命令：/read、/list、/search、/write 操作 SQL 脚本文件
- 默认全本地运行，不发送数据到外部服务器

## 适用场景

- 在 SSMS 里向本地模型提问 T-SQL 优化问题
- 读取 SQL 脚本让 AI 审查并给出改进建议
- 生成存储过程等 SQL 代码
- 数据不出本机的私有环境数据库开发

## 场景标签

`聊天机器人` `代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: **A powerful SSMS extension for chatting with local Large Language Models directly in SQL Server Management Studio—c
> L17: - **Multiple LLM Support**: Works with Ollama, LM Studio, OpenAI-compatible endpoints, and custom APIs
> L23: - **Native SSMS Integration**: Access via View → Other Windows → Local LLM Chat

## 星数曲线

```mermaid
xychart-beta
    title "markusbegerow/local-llm-chat-ssms 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4fa7fdad78af` · [字段定义](../../DATASET.md)*
