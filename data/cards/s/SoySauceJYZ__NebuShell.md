# SoySauceJYZ/NebuShell

⭐ 14 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/SoySauceJYZ/NebuShell) · [官网](https://soysaucejyz.github.io/NebuShell/) · 组织维护 · 中文 README

**给 DevOps 的 AI SSH 客户端：内置可确认执行的运维 Agent**

基于 Electron + React 的跨平台桌面 SSH 客户端，提供多标签终端、递归分屏、SFTP 双栏文件管理、Monaco 编辑器、加密主机金库（主密码本地存储）、Docker 容器管理、代理管理与监控面板。内置 OpenAI 兼容的运维 Agent，支持 run_command/transfer_file 等工具调用，执行前须经过 plan-and-confirm 确认流程，可操作远程主机与本地机器。另提供无头 Linux 服务器的 Web 版（Docker 镜像或 systemd 部署）与内置 MCP 服务器供 Claude Code/Cursor 等调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容运维 Agent，工具调用前强制 plan-and-confirm 确认
- 加密金库本地存储主机/密码/密钥，无云账号
- Web 版支持无头 Linux 服务器，浏览器访问完整功能
- 内置 MCP 服务器（Bearer 鉴权+审计日志）供外部 Agent 使用

## 适用场景

- 通过对话让 Agent 代为排查和运维多台服务器
- 集中管理 SSH 主机、SFTP 文件与 Docker 容器
- 在无桌面环境的服务器上用浏览器使用完整客户端
- 把已保存的服务器暴露给 Claude Code/Cursor 经 MCP 操作

## 场景标签

 · 领域:开发运维/基础设施工具

## 证据(README 行号)

> L12: **An AI‑agent‑powered SSH client / 由 AI 智能体驱动的运维终端**
> L39: - 🤖 **Built‑in AI ops agent** — an OpenAI‑compatible agent that can `run_command`, `transfer_file`, `read_command_o

## 星数曲线

```mermaid
xychart-beta
    title "SoySauceJYZ/NebuShell 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-14", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `b7d3e0133275` · [字段定义](../../DATASET.md)*
