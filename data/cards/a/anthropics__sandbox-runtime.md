# anthropics/sandbox-runtime

⭐ 7,537 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/anthropics/sandbox-runtime) · 组织维护

**为 AI agent 进程提供 OS 级文件系统与网络沙箱的工具**

Anthropic 开源的轻量沙箱工具 srt，无需容器即可在 OS 层对任意进程强制文件系统读写限制与网络域名白名单，用于沙箱化 AI agent、本地 MCP 服务器和 bash 命令。macOS 使用 sandbox-exec 动态生成 Seatbelt 配置，Linux 使用 bubblewrap 加网络命名空间隔离，网络流量经由宿主上的 HTTP/SOCKS5 代理按允许列表中介。提供 CLI、TypeScript 库和独立代理三种形态。README 标注为 Beta 研究预览，API 与配置格式可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 OS 原生沙箱原语（sandbox-exec/bubblewrap）实现，无需容器
- 文件系统 deny-then-allow 读与 allow-only 写、网络默认全拒绝的双隔离模型
- 支持沙箱化 MCP 服务器并在 macOS 提供违规实时监控
- CLI、库、独立代理 srt proxy 三种使用形态，支持运行中通过 control-fd 更新配置

## 适用场景

- 为 Claude Code 等 AI agent 的文件与网络访问加安全边界
- 限制本地 MCP 服务器可读写的目录与可访问域名
- 隔离运行不信任的 bash 命令而不使用容器

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS lev
> L9: > The Sandbox Runtime is a research preview developed for Claude Code to enable safer AI agents. It's being made ava
> L28: This package provides a standalone sandbox implementation that can be used as both a CLI tool and a library. It's d

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/sandbox-runtime 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 7115 --> 7575
    line [7153, 7167, 7174, 7190, 7202, 7212, 7227, 7245, 7274, 7288, 7304, 7322, 7327, 7346, 7370, 7390, 7406, 7416, 7427, 7440, 7469, 7482, 7492, 7502, 7509, 7537]
```

2026-11-17 7,153 → 2026-12-16 7,537（+384）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `e1da03ef4da3` · [字段定义](../../DATASET.md)*
