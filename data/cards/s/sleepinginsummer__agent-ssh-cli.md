# sleepinginsummer/agent-ssh-cli

⭐ 90 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/sleepinginsummer/agent-ssh-cli) · [官网](https://www.npmjs.com/package/agent-ssh-cli) · 个人维护 · 中文 README

**给 AI Agent 用的 SSH 命令行工具：远程执行与文件传输**

参考 classfang/ssh-mcp-server 的能力设计改写为独立 CLI（agentsshcli），把 SSH 远程执行、上传下载、连接配置管理封装为 Agent 可调用的本地命令。上传支持临时文件、断点续传与失败重试；通过命令白/黑名单正则限制可执行命令；内置仅监听本机的可视化配置编辑器，支持分组、标签、跳板机、SOCKS5 代理；凭据加密写入 secrets.json，并按 known_hosts 核对服务器公钥指纹。需 Node.js ≥18 与 npm ≥8，提供 macOS/Linux/Windows 预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程执行、上传（断点续传）、下载、连接列表管理等子命令
- 命令白名单/黑名单正则限制与 --json 结构化输出
- known_hosts 指纹核对、密码加密存储与 sudo/su 提权支持
- 本地回环地址的可视化配置编辑器与 Agent Skill（SKILL.md）集成

## 适用场景

- 让 AI Agent 代为执行服务器运维命令与部署
- 通过黑白名单约束 Agent 可在远端运行的命令
- 管理多台 SSH 服务器的连接、分组与标签配置
- 上传部署包到远端并支持中断续传

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: 基于 CLI 的 SSH 代理工具，按 ssh-mcp-server 的能力映射为 Agent 可调用的远端操作能力。
> L20: 本项目参考 classfang/ssh-mcp-server 的 SSH 操作能力设计，改写为独立 CLI 形式。感谢原项目提供的思路和能力基础。

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-ssh-cli 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 89 --> 92
    line [90, 91, 90, 90]
```

2026-11-22 90 → 2026-12-21 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1ac23f51c88f` · [字段定义](../../DATASET.md)*
