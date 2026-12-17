# sleepinginsummer/agent-ssh-cli

⭐ 91 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/sleepinginsummer/agent-ssh-cli) · [官网](https://www.npmjs.com/package/agent-ssh-cli) · 个人维护 · 中文 README

**把 SSH 远程运维封装为 Agent 可调用的 CLI 工具**

参考 ssh-mcp-server 能力设计改写的独立 CLI，支持列出本机 SSH 连接配置、在远端执行命令、上传/下载文件（含临时文件、断点续传、失败重试）、跳板机与 SOCKS5 代理、sudo/su 提权，以及命令黑白名单限制可执行命令。附带仅监听本机回环地址的可视化配置编辑器，凭据加密存储于 secrets.json，known_hosts 指纹校验。通过 SKILL.md 集成到 AI agent，JSON 输出便于脚本和 AI 解析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程执行、文件上传/下载、连接复用，封装为 agentsshcli 命令
- 命令黑白名单（JS RegExp）限制 agent 可执行命令
- 上传断点续传与大小校验；--json 输出真实退出码
- known_hosts 指纹校验与凭据加密存储

## 适用场景

- 让 AI agent 自动运维服务器、部署和更新 docker
- 批量管理多台 SSH 服务器连接、分组与标签
- 给 agent 配置命令白名单后执行受限远端操作
- 在浏览器可视化编辑 SSH 连接配置并测试连接

## 场景标签

 · 领域:开发者工具/远程运维

## 证据(README 行号)

> L3: 基于 CLI 的 SSH 代理工具，按 ssh-mcp-server 的能力映射为 Agent 可调用的远端操作能力。
> L20: 本项目参考 classfang/ssh-mcp-server 的 SSH 操作能力设计，改写为独立 CLI 形式。感谢原项目提供的思路和能力基础。

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-ssh-cli 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-12-17"]
    y-axis "stars" 86 --> 91
    line [87, 88, 89, 90, 90]
```

2026-11-18 87 → 2026-12-17 90（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `af8722cebcd8` · [字段定义](../../DATASET.md)*
