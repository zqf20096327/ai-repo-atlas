# Kernel-Hunter/mudroom

⭐ 28 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Kernel-Hunter/mudroom) · [官网](https://kernel-hunter.github.io/mudroom/) · 个人维护

**在沙盒克隆中运行编码 agent，按 PR 方式审查其改动**

Mudroom 将 Claude Code、Codex、Gemini CLI、opencode、Aider 等编码 agent 运行在项目副本上：macOS 用 Apple container 启动每会话一个的 Linux micro-VM，Linux/Windows/Intel Mac 的 CLI 用 Docker 或 Podman。沙盒默认无网络出口，仅代理放行 agent API 主机与用户添加的主机，并记录每条连接；.env、SSH 密钥等默认不进入副本。agent 完成后以文件/hunk 级勾选的 diff 界面审查改动，支持一步撤销与每 5 分钟快照。README 标注为早期原型。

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

- 写时复制克隆运行 agent，真实项目目录永不挂载
- 默认锁定的网络白名单代理与逐连接日志
- 文件/hunk 级勾选审查、一步撤销与 5 分钟快照时间线
- 五种内置 agent，也可运行任意命令；支持账号登录、API key 或本地模型

## 适用场景

- 让编码 agent 在隔离沙盒里改代码，审查后再应用到项目
- 限制 agent 只能访问指定的 API 主机
- 部分采纳 agent 的改动（按文件或按 hunk）并可撤销

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: **Mudroom** runs coding agents like Claude Code, Codex, Gemini CLI, opencode
> L19: alternative to cloud agent sandboxes, and your real folder is never mounted.

## 星数曲线

```mermaid
xychart-beta
    title "Kernel-Hunter/mudroom 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 21 --> 29
    line [22, 23, 24, 25, 26, 28, 28]
```

2026-12-04 22 → 2027-01-02 28（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c0e7c0e116c7` · [字段定义](../../DATASET.md)*
