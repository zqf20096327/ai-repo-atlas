# sleepinginsummer/agent-ssh-cli

⭐ 90 · Rust · MIT · 推送 2026-11-16 · [GitHub](https://github.com/sleepinginsummer/agent-ssh-cli) · [官网](https://www.npmjs.com/package/agent-ssh-cli) · 个人维护 · 中文 README

**把 SSH 远程操作封装为 Agent 可调用 CLI 命令的工具**

参考 classfang/ssh-mcp-server 能力设计改写的独立 CLI（Rust/Node 生态，npm 分发），提供远端命令执行、文件上传下载（.part 临时文件与断点续传）、连接复用 daemon、命令黑白名单，以及仅监听 127.0.0.1 的浏览器可视化配置编辑器。通过 SKILL.md 供 Claude Code/Codex 等 agent 集成调用；支持跳板机、SOCKS5 代理、known_hosts 指纹确认、密码加密存储与 sudo/su 提权。面向使用 AI agent 进行服务器运维的开发者。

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

- 远端执行、文件上传下载、连接复用与命令黑白名单封装为本地 CLI 命令
- SKILL.md 集成，供 agent 调用；JSON 输出含真实退出码便于 AI 解析
- 可视化配置编辑器仅监听 127.0.0.1，密码加密写入 secrets.json
- known_hosts 指纹确认、跳板机、SOCKS5 代理与 sudo/su 提权支持

## 适用场景

- 让 AI agent 自动执行服务器运维与部署任务
- agent 远程上传产物、更新 docker 部署
- 通过命令黑白名单限制 agent 可执行的远端命令

## 场景标签

 · 领域:开发者工具/运维

## 证据(README 行号)

> L3: 基于 CLI 的 SSH 代理工具，按 ssh-mcp-server 的能力映射为 Agent 可调用的远端操作能力。
> L20: 本项目参考 classfang/ssh-mcp-server 的 SSH 操作能力设计，改写为独立 CLI 形式。感谢原项目提供的思路和能力基础。
> L44: 安装请阅读 https://github.com/sleepinginsummer/agent-ssh-cli/blob/main/AI_INSTALL.md，按说明安装 CLI 并添加 `SKILL.md`。

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-ssh-cli 星数(近 10 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-28"]
    y-axis "stars" 84 --> 91
    line [85, 86, 85, 87, 88, 87, 88, 89, 90, 90]
```

2026-10-26 85 → 2026-11-28 90（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `0bd784523549` · [字段定义](../../DATASET.md)*
