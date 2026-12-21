# 1cli-team/one-cli

⭐ 12 · Go · 推送 2026-12-17 · [GitHub](https://github.com/1cli-team/one-cli) · [官网](https://www.1cli.dev) · 组织维护 · 中文 README

**面向 AI 编程时代的多语言工作区管理与零落盘密钥 CLI**

单文件静态 Go 二进制的多语言工作区 CLI：统一创建、组合与运行 Go/TypeScript/Python/Bun/Deno/Flutter/Swift 模块，提供多服务交互式任务 TUI、内嵌本机浏览器 Dashboard 与工作区级密钥注入。密钥运行时从 Infisical 拉取并注入进程内存，不在磁盘生成 .env 文件，以降低编码 Agent 读取本地密钥文件的风险。提供国内镜像预设、SSH 免端口转发登录、内置 Agent Skills 与结构化 JSON 输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时注入密钥到进程内存，磁盘零 .env 文件
- one run 提供多语言任务 TUI 与实时日志搜索
- one serve 内嵌本机浏览器 Dashboard，单二进制交付
- 内置 Agent Skills 与 -o json 结构化输出，支持 SSH 无浏览器登录

## 适用场景

- 让编码 Agent 在不接触本地密钥文件的环境下运行项目
- 一个 CLI 统一管理含多种语言的 monorepo 工作区
- 国内网络环境下为各语言运行时与工具配置下载镜像
- 在 SSH 远程服务器上完成 CLI 登录与工作区管理

## 场景标签

 · 领域:开发者工具/工作区与密钥管理

## 证据(README 行号)

> L8: **Polyglot workspace CLI & zero-disk secret manager for the AI coding era** — create full-stack modules, run multi-l
> L24: - **Zero `.env` files on disk / 零 `.env` 落盘，防止 AI Agent 误读密钥**：Coding agents (Claude Code, Cursor, Codex) routinely
> L176: - Templates and official One skills ship embedded in the CLI binary. New workspaces install embedded skills and re

## 星数曲线

```mermaid
xychart-beta
    title "1cli-team/one-cli 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-19 12 → 2026-12-21 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0f58fe758fb5` · [字段定义](../../DATASET.md)*
