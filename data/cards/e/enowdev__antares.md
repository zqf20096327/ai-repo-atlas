# enowdev/antares

⭐ 101 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/enowdev/antares) · [官网](https://antares.enowx.ai) · 个人维护

**自托管二进制的授权渗透测试 AI agent 与助手**

以单个 Go 二进制交付的自托管 AI agent，面向授权渗透测试场景：内置 7,000+ 测试流程，专家 agent 对目标进行映射、按 OWASP 测试 Web 应用与 API，记录带复现步骤的发现并生成报告。提供文件读写、持久 shell、真实浏览器（DevTools 协议驱动 Chromium）、长期记忆与内置 RAG 检索索引；含 React dashboard、TUI、桌面应用，可从 Telegram/Discord 接入。模型经 OpenAI 兼容端点及 Anthropic/Gemini 原生适配接入，存储支持 SQLite/Postgres。README 声明为早期版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 7,000+ 测试流程内置于二进制，仅限授权测试
- 工具覆盖文件、shell、真实浏览器、记忆与 RAG
- 十三个专家角色，含受 scope 控制的安全角色集
- 单二进制自托管，支持 Linux/macOS/Windows 与桌面应用

## 适用场景

- 对已授权目标执行 Web/API 渗透测试并生成报告
- 自托管运行 AI agent 处理安全评估工作流
- 通过 Telegram/Discord 与 agent 交互
- 用浏览器与 HTTP 指纹工具测试反爬场景下的目标

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  A self-hosted AI pentest agent and assistant, in one binary.
> L28: - **Authorized penetration testing.** Point it at a target you may test:
> L29:  specialist agents map it, test web apps against OWASP and test APIs, record

## 星数曲线

```mermaid
xychart-beta
    title "enowdev/antares 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 97 --> 103
    line [98, 99, 100, 101, 102, 101, 102, 101, 102, 101, 101]
```

2026-12-04 98 → 2027-01-02 101（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `05e38e110274` · [字段定义](../../DATASET.md)*
