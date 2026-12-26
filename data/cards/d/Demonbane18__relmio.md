# Demonbane18/relmio

⭐ 68 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Demonbane18/relmio) · [官网](https://relmio.jpfusin.tech/) · 个人维护

**让 n8n/本地应用通过 ChatGPT 等 AI 登录获取模型接入的本地工具**

Relmio 是一个 npm 分发的本地向导工具，为 ChatGPT、Codex 客户端和 SuperGrok 提供独立的本地集成，把 AI 登录（如 Sign in with ChatGPT）接到自托管 n8n 和私有本地应用上。向导在 127.0.0.1 运行，逐步询问 n8n 位置与所用 AI，自动发现 n8n 及其 Docker 网络；提供 relmio start/stop/status/open/doctor 等生命周期命令管理回环仪表盘与九类连接。README 明确条款合规性与 VPS 持久令牌存储仍未解决。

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

- 前台向导在 127.0.0.1 运行，自动发现 n8n 与其 Docker 网络
- 为 ChatGPT/Codex/SuperGrok 提供相互独立的本地集成
- relmio doctor 检查 Node.js、Docker 与连接状态并输出 JSON 报告
- 可管理九个连接：n8n、ChatGPT、Claude、Grok、本地模型等

## 适用场景

- 让自托管 n8n 工作流使用 ChatGPT 订阅登录
- 在本地应用中接入 AI 登录而不导入平台 API key
- 用向导统一安装、更新、修复已建立的 AI 连接

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Relmio provides separate local integrations for ChatGPT, Codex clients, and
> L91: The command opens the foreground wizard on `127.0.0.1` without creating
> L94: The wizard asks one question per screen: **Where is your n8n?**, then **Which AI

## 星数曲线

```mermaid
xychart-beta
    title "Demonbane18/relmio 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-25", "2026-12-26"]
    y-axis "stars" 67 --> 70
    line [68, 69, 68, 68]
```

2026-11-27 68 → 2026-12-26 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c7b9750fa473` · [字段定义](../../DATASET.md)*
