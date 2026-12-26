# ThreePalmTrees/Contrails

⭐ 19 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ThreePalmTrees/Contrails) · [官网](https://getcontrails.com) · 个人维护

**自动将 AI 编码代理会话捕获为可检索 Markdown 的桌面应用**

基于 Wails v3（Go + React + TypeScript）的 macOS/Windows/Linux 桌面应用，实时监控 VS Code Copilot、Copilot CLI、Claude Code、OpenCode、Codex 五类代理的会话文件（fsnotify、Stop hook 信号、SQLite 读取等机制），解析为人类可读的 Markdown 写入项目内 contrails/ 目录，保留修复 bug 与实现功能背后的推理过程，供后续开发时引用。支持多代理项目、删除会话标记、可选匿名遥测与自动更新。Linux 需 GTK 3 与 WebKit2GTK 4.1 运行库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现并实时监控五类编码代理的会话文件
- 解析为保留文本、思考块、工具调用顺序的 Markdown
- VS Code Copilot 与 Copilot CLI 共享一个开关，支持多代理项目
- 可选 PostHog 匿名遥测与 GitHub Releases 自动更新

## 适用场景

- 把代理会话纳入仓库历史，保留修复问题的推理过程
- 后续开发相关功能时让代理参考之前的推理记录
- 同时使用多个编码代理的项目统一管理会话

## 场景标签

 · 领域:开发者工具/AI 代理会话管理

## 证据(README 行号)

> L15: Contrails is an opensource app (macOS, Windows and Linux) that:
> L16: 1. Watches your coding agent sessions _(VS Code Copilot, Copilot CLI, Claude Code, OpenCode, and Codex)_
> L24: Built with Wails v3.1.0 (Go + React + TypeScript).

## 星数曲线

```mermaid
xychart-beta
    title "ThreePalmTrees/Contrails 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `68891a6a13f3` · [字段定义](../../DATASET.md)*
