# Snortom/XAiStudio

⭐ 3 · 推送 2026-12-27 · [GitHub](https://github.com/Snortom/XAiStudio) · [官网](https://www.coderstudio.cn/) · 组织维护 · 中文 README

**面向开发者的桌面工作台，集成 API 调试、SSH、数据库与 AI 助手**

官方发行仓库（不含源代码），提供 Windows/macOS/Linux/HarmonyOS 安装包。应用将 API 调试、SSH/SFTP、数据库客户端、项目管理、笔记、待办、流程图等开发工具整合为一体，其中 AI 助手接入多服务商模型与本地 Ollama，可自然语言生成 SQL/Shell/测试用例、支持工具调用与 RAG 问答。本地功能免登录可用，云端 AI 与自动更新需登录账号并按会员等级限制配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI 兼容接口、Claude、DeepSeek、通义千问、Kimi、Gemini 及 Ollama 本地模型
- 按任务类型自动路由模型，隐私敏感任务可强制本地模型
- 全局 Copilot 支持工具调用完成多步任务，高危操作需确认
- 密钥使用 safeStorage 结合系统密钥环本地加密存储

## 适用场景

- 在一个应用内完成 API 调试、远程管理与数据库操作
- 用自然语言生成和优化 SQL、Shell 命令
- 在笔记中基于知识库做 RAG 问答与续写润色
- 无网络或隐私敏感场景使用 Ollama 本地模型获得 AI 帮助

## 场景标签

`AI 助手` `RAG` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L9: XAiStudio（原 Coder Studio）是一款面向开发者的一站式桌面工作台，将 API 调试、SSH / SFTP 远程管理、数据库客户端、AI 助手、项目管理、笔记、待办、流程图与思维导图整合在同一个应用中。
> L130: AI 已深度融入 API 调试、数据库、SSH、笔记、待办与项目管理等日常开发环节，无需切换到其他聊天工具，在当前位置即可获得帮助。
> L134: - 支持 OpenAI 兼容接口、Anthropic Claude、DeepSeek、通义千问、Kimi、Gemini、Ollama 本地模型，以及系统代理与 one-api 类自建网关。

## 星数曲线

```mermaid
xychart-beta
    title "Snortom/XAiStudio 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `211f24ea8e1d` · [字段定义](../../DATASET.md)*
