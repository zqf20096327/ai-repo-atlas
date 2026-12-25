# Kernel-Hunter/mudroom

⭐ 26 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Kernel-Hunter/mudroom) · [官网](https://kernel-hunter.github.io/mudroom/) · 个人维护 · 中文 README

**在本地 VM 沙箱中运行编码 agent 并按 PR 方式审查其改动**

在项目克隆（copy-on-write）上运行 Claude Code、Codex、Gemini CLI、opencode、Aider 等编码 agent，置于 Linux micro-VM 中，网络默认锁定、仅放行允许的主机并记录每条连接。agent 完成后以类似 pull request 的界面逐文件、逐 hunk 勾选采纳改动，支持一键撤销与每 5 分钟快照回溯。默认排除 .env、SSH 密钥等敏感文件。macOS 提供图形应用与 CLI（Apple silicon、macOS 26+），Linux/Windows/Intel Mac 为 CLI，依赖 Docker 或 Podman。状态为早期原型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每会话一个 VM（Apple container，或 Docker/Podman 配合 gVisor/Kata），项目目录永不挂载
- 网络 allowlist 默认全锁，代理仅放行 agent API 主机，并记录每条连接日志
- 按文件/按 hunk 的 diff 审查与采纳，支持撤销与应用中途被杀的恢复
- 快照时间线回放：拖动滑块查看任意时点之后的改动

## 适用场景

- 让编码 agent 在隔离沙箱里改代码，避免误删文件或访问任意主机
- 审查并选择性采纳 agent 的改动，像处理 PR 一样
- 在沙箱中观察 agent 尝试访问的所有网络主机并按需放行
- 避免敏感密钥文件进入 agent 的工作副本

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **Mudroom** runs coding agents like Claude Code, Codex, Gemini CLI, opencode
> L19: alternative to cloud agent sandboxes, and your real folder is never mounted.
> L229: Coding agents work best with permission prompts turned off, and that means

## 星数曲线

```mermaid
xychart-beta
    title "Kernel-Hunter/mudroom 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-25"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 25, 26]
```

2026-11-26 21 → 2026-12-25 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8c61df526f05` · [字段定义](../../DATASET.md)*
