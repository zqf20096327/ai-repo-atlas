# Demonbane18/relmio

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Demonbane18/relmio) · [官网](https://relmio.jpfusin.tech/) · 个人维护

**把 ChatGPT/SuperGrok/Claude 登录接入本地与自托管 n8n 的工具**

Relmio 是一个 Node.js CLI/向导工具，为 ChatGPT、Codex 客户端、SuperGrok 与 Claude 分别提供本地集成，把用户的 AI 订阅登录（OAuth/会话）接到私有本地应用与自托管 n8n，不转换为平台 API key。它以前台向导或后台 dashboard（127.0.0.1 回环）运行，提供安装向导、setup guide、relmio doctor 健康检查与生命周期命令（start/status/open/stop）。要求 Node.js 24/26，VPS 持久令牌存储与条款合规性被声明为未决问题。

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

- 分别管理 ChatGPT、Codex、SuperGrok、Claude 四类本地连接，凭据留在本地
- 向导式 n8n 连接配置与 dashboard 服务状态刷新
- relmio doctor 检查 Node.js、Docker 与连接状态
- 支持本地与 VPS（自托管 n8n）两种部署路径

## 适用场景

- 让自托管 n8n 工作流使用 ChatGPT 订阅登录
- 在本地 dashboard 集中管理多个 AI 连接状态
- 把 SuperGrok 会话接入远程 n8n

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Relmio provides separate local integrations for ChatGPT, Codex clients, and
> L89: The command opens the foreground wizard on `127.0.0.1` without creating
> L160: `relmio doctor` checks Node.js, Docker and the Relmio connections on this

## 星数曲线

```mermaid
xychart-beta
    title "Demonbane18/relmio 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 67 --> 70
    line [68, 69, 69]
```

2026-11-25 68 → 2026-12-24 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8113cd655187` · [字段定义](../../DATASET.md)*
