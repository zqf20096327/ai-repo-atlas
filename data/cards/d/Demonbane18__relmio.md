# Demonbane18/relmio

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Demonbane18/relmio) · [官网](https://relmio.jpfusin.tech/) · 个人维护

**把 ChatGPT/Codex/SuperGrok 登录接入本地 n8n 的凭据编排向导**

Relmio 以 npm 包与本地向导形式提供，在 127.0.0.1 运行仪表盘，为 ChatGPT、Codex 客户端与 SuperGrok 分别建立本地集成，将 OAuth 登录连接到私有本地应用与自托管 n8n。机制上使用 OpenAI 文档化的 Sign in with ChatGPT 协议，身份、计划权限与模型访问分开校验；提供 relmio doctor 环境检查、sidecar 更新、VPS 设置与无障碍的流式测试控制台。Claude 与本地模型适配为实验性；README 声明 VPS 持久令牌存储及条款合规性未决。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ChatGPT/Codex/SuperGrok 三套独立本地集成，凭据保存在本地
- relmio doctor 检查 Node.js、Docker 与连接状态并以 JSON 输出
- npx/npm/Homebrew/托管启动器多途径安装，带设置引导向导
- Claude 订阅与本地模型（实验性）接入 n8n

## 适用场景

- 自托管 n8n 时用 ChatGPT 订阅登录调用模型
- 本地仪表盘统一管理九个连接服务的状态
- 通过 SuperGrok OAuth 伴随进程为远程 n8n 增加 Chat 能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Relmio provides separate local integrations for ChatGPT, Codex clients, and
> L90: The command opens the foreground wizard on `127.0.0.1` without creating
> L161: `relmio doctor` checks Node.js, Docker and the Relmio connections on this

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `64cee889ecf7` · [字段定义](../../DATASET.md)*
