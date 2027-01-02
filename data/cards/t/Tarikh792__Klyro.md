# Tarikh792/Klyro

⭐ 3 · Python · 推送 2026-11-18 · [GitHub](https://github.com/Tarikh792/Klyro) · 个人维护

**基于 Streamlit 与 GroqCloud 的对话式 AI Web 应用**

以 Python 和 Streamlit 构建的对话应用，通过 GroqCloud 接入 GPT-OSS 20B 模型，提供流式输出、会话内聊天历史、新建会话与暗色主题界面；API 密钥通过 Streamlit Secrets 管理。README 声明该项目不训练也不托管自有基础模型，聊天记录仅存于当前会话，响应依赖 GroqCloud API 的可用性与速率限制；认证、持久化存储与自动化评估尚未实现，持久化会话（SQLite）、文档问答等列入未来计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 GroqCloud 接入 GPT-OSS 20B 并流式输出回答
- 会话内维护聊天上下文，支持一键新建会话
- API 凭据经 Streamlit Secrets 管理，避免提交密钥

## 适用场景

- 搭建一个可流式对话的 LLM 网页应用
- 作为 GroqCloud API 接入的入门示例项目
- 在会话内进行带上下文的多轮对话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Klyro is a conversational AI web application built with Python, Streamlit, and GroqCloud. It combines a modern dark-
> L9: - **AI Conversations:** Powered by GPT-OSS 20B through GroqCloud.
> L71: - The application does not train or host its own foundation model.

## 星数曲线

```mermaid
xychart-beta
    title "Tarikh792/Klyro 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7044d0aac469` · [字段定义](../../DATASET.md)*
