# Demonbane18/relmio

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Demonbane18/relmio) · [官网](https://relmio.jpfusin.tech/) · 个人维护

**为自托管 n8n 用户提供本地向导安装 OpenAI OAuth sidecar**

Relmio 是一个本地浏览器安装向导，帮助用户在自托管 n8n 旁边部署 ChatGPT、Codex 客户端与 SuperGrok 的本地 OAuth 集成。其流程基于 OpenAI 的 Sign in with ChatGPT 协议分别核验身份、计划权限与模型访问，凭证保留在本地（~/.n8n-openai-oauth）。通过 npx 或全局 npm 命令运行，仪表盘管理九个连接服务的状态。Claude 适配器为实验性，要求用户自行在官方 Claude Code CLI 登录；README 明确声明不承诺 OpenAI/Anthropic 条款合规，VPS 持久 token 存储等问题保持开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地浏览器向导在 127.0.0.1 运行，逐步引导安装与排错
- ChatGPT/Codex/SuperGrok 三套独立本地集成，凭证互不混用
- 仪表盘管理九个服务状态，不显示存储的密钥
- 安装与升级前展示审查计划，旧凭证卷保持不动

## 适用场景

- 为自托管 n8n 接入 ChatGPT 订阅的本地 OAuth sidecar
- 在同一台机器或 VPS 上管理多个 AI 会话连接服务
- 在本地安全地完成 Claude Code 订阅与 n8n 的配套部署

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Relmio provides separate local integrations for ChatGPT, Codex clients, and
> L191: **Refresh status** shows nine dashboard services: Codex App Server, Codex Chat
> L206: ## Claude subscription (experimental)

## 星数曲线

```mermaid
xychart-beta
    title "Demonbane18/relmio 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-12-02", "2026-12-03"]
    y-axis "stars" 58 --> 70
    line [59, 60, 67, 68, 69, 69]
```

2026-10-31 59 → 2026-12-03 69（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e1cb70329c64` · [字段定义](../../DATASET.md)*
