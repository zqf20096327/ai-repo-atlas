# lexuss1979/ssh-commander

⭐ 29 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lexuss1979/ssh-commander) · 个人维护 · 中文 README

**个人 AI DevOps：经 SSH 在 VPS 上部署项目并排查故障**

本地运行的 Web 应用（Docker Compose 部署，默认 localhost），通过 SSH 连接用户自己的 Linux 服务器，提供终端、SFTP 文件管理、Docker Explorer、数据库、systemd、Nginx、端口隧道、cron、包更新等运维功能。AI agent 使用用户自备的 OpenAI 兼容 API key，可代为调查并修复问题，写操作需用户逐条批准，读取操作受允许清单限制。面向不想先成为 Linux 管理员的开发者/自托管用户；MIT 许可，无账号与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 执行变更前需 UI 中批准/拒绝，写操作默认等待确认
- 终端（xterm.js PTY）、SFTP、Docker、数据库、systemd、Nginx 等一站式服务器管理
- OpenAI 兼容 API 接入，含 DeepSeek 预设、工具调用、Plan 模式与 per-profile 持久记忆
- 无需 API key 也可使用终端/文件/Docker 等手动工具

## 适用场景

- 租了新 VPS 后让 agent 安装 Nginx、配置站点并验证可访问
- 网站宕机时让 agent 读取日志、检查服务并提议修复
- 对服务器做只读安全审计并解释需关注的事项
- 在单个界面管理多台项目服务器与端口转发

## 场景标签

 · 领域:运维/服务器管理

## 证据(README 行号)

> L11: Describe what you need. ssh-commander's AI agent connects to your server over SSH, investigates problems, runs audi
> L141: - OpenAI-compatible API with tool calling (OpenAI, OpenRouter, vLLM, DeepSeek, …).
> L56: Run ssh-commander **on your own computer** with Docker Compose v2. The prebuilt **1.0.0** image supports amd64/arm6

## 星数曲线

```mermaid
xychart-beta
    title "lexuss1979/ssh-commander 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-12-03 28 → 2027-01-02 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `77e66102f364` · [字段定义](../../DATASET.md)*
