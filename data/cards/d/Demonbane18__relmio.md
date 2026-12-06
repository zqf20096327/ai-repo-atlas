# Demonbane18/relmio

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Demonbane18/relmio) · [官网](https://relmio.jpfusin.tech/) · 个人维护

**面向自托管 n8n 用户的本地浏览器向导，安装 OAuth 凭据 sidecar**

Relmio 是一个本地浏览器向导（npm 包），帮助自托管 n8n 用户接入 ChatGPT 登录、Codex 客户端与 SuperGrok 会话等凭据通道：通过 OpenAI 文档化的 Sign in with ChatGPT 协议在本地 127.0.0.1 起向导，检查身份、计划授权与模型访问；凭据保存在本地用户控制的目录，不转换为 Platform API key。提供 Test AI Chat 流式控制台、带语音友好状态提示的向导引导、API-key 旧端点退役流程，以及实验性的 Claude Code 与 SuperGrok 适配器。VPS 持久令牌存储等条款问题在 README 中标注为未解决。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Sign in with ChatGPT 协议的本地 OAuth sidecar 安装向导
- 支持 ChatGPT、Codex、SuperGrok、Claude Code（实验）多通道接入 n8n
- 凭据仅本地保存，不转换为 OpenAI Platform API key
- 提供 npm/NPX 与托管安装器、全局命令与生命周期管理（start/status/open/stop）

## 适用场景

- 给自托管 n8n 工作流接入 ChatGPT 登录凭据
- 在本地或 VPS 上管理 OAuth sidecar 的安装与升级
- 为 n8n 添加 SuperGrok 或 Claude 订阅的私有伴随连接

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Bring your AI sign-ins to your tools. Keep every credential where it belongs.
> L13: Relmio provides separate local integrations for ChatGPT, Codex clients, and
> L171: OpenAI documents dynamic registration for local open-source apps without a

## 星数曲线

```mermaid
xychart-beta
    title "Demonbane18/relmio 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-12-02", "2026-12-06"]
    y-axis "stars" 59 --> 70
    line [60, 67, 68, 69, 69]
```

2026-11-06 60 → 2026-12-06 69（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5843676ae650` · [字段定义](../../DATASET.md)*
