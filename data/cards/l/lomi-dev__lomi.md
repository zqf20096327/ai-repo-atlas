# lomi-dev/lomi

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/lomi-dev/lomi) · [官网](https://lomi.dev/) · 个人维护

**面向终端驱动开发的开源桌面工作区**

基于 Tauri 2 与 Rust 构建的本地开发工作区，支持 macOS/Linux/Windows。在单窗口中并排排列原生终端、代码编辑器、浏览器预览和 Git 视图，按命名工作区组织任务，切换时终端保持后台运行。AI 部分：在终端中运行 Claude Code、Codex、Gemini CLI 等 CLI agent 并经 MCP 连接工作区（需用户批准），支持以 CLI 订阅或自有 API key 驱动的聊天线程。无账户强制与遥测，API key 存于系统凭据库。提供安装包下载与源码构建两条途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单窗口并排排列原生终端、编辑器、浏览器预览与 Git 视图
- 在终端中运行 Claude Code、Codex、Gemini CLI 等 agent 并经 MCP 连接工作区
- 支持 Bash/Zsh/Fish/PowerShell/命令提示符/WSL 多种终端
- 无遥测，API key 存于系统凭据存储，历史保留在本地

## 适用场景

- 在同一个窗口里同时查看终端、编辑器与本地开发服务器预览
- 将编码 agent 以 MCP 方式接入本地工作区协同工作
- 按任务分工作区管理多个项目的 Git 与终端

## 场景标签

 · 领域:开发者工具/桌面工作区

## 证据(README 行号)

> L3:  The open-source desktop workspace for terminal-driven development.
> L22: Lomi is a local development workspace for macOS, Linux and Windows. Open a
> L52: - **Coding agents:** CLI integrations on macOS and Linux, plus MCP workspace

## 星数曲线

```mermaid
xychart-beta
    title "lomi-dev/lomi 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-24"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-25 22 → 2026-12-24 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d80183bded84` · [字段定义](../../DATASET.md)*
