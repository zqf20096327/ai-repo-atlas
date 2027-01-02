# nodemode-dev/formskills

⭐ 10 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/nodemode-dev/formskills) · [官网](https://formai.tools/download/?utm_source=github) · 组织维护

**集中浏览、编辑并安装 FormAI 系列 agent 技能的桌面工具**

用 Rust 与 Tauri 2 构建的跨平台桌面应用，将 FormAI 系列各应用已发布的 agent 技能集中到一个本地库：按应用/主题浏览、全文搜索、校验 SKILL.md 格式、下载 zip，并在副本上编辑（只读原件、更新时提示差异）。技能以文本形式阅读、从不执行；可安装到 Claude Code、Codex、Cursor 三类 agent 的技能目录。所有窗口操作均有对应 JSON 输出的 CLI 命令，支持沙盒扩展机制，目录校验采用签名与 SHA-256。更新需通过 FormPortal 或手动下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个桌面端集中读取、搜索、校验、下载全部 FormAI 应用已发布技能
- 编辑副本机制：原件只读，新版本变更时标记提示
- CLI 与窗口共用同一引擎，命令输出 JSON
- 技能安装到 Claude Code / Codex / Cursor 的本地技能目录

## 适用场景

- 在本地查找并审阅 FormAI 系列应用发布的 agent 技能
- 把技能批量安装到自己的 Claude Code / Codex / Cursor 环境
- 修改技能副本并打包为 zip 自用

## 场景标签

 · 领域:AI 开发工具/agent 技能管理

## 证据(README 行号)

> L7:  then install them into Claude Code, Codex or Cursor. Runs on your own computer.
> L51:  Agents Claude Code (<code>~/.claude/skills</code>) · Codex (<code>~/.agents/skills</code>) · Cursor (<code>~/.curs
> L55: Every action in the window is also a `formskills-cli` command that prints JSON, run through the `./formskills cli` 

## 星数曲线

```mermaid
xychart-beta
    title "nodemode-dev/formskills 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-14"]
    y-axis "stars" 5 --> 10
    line [6, 7, 8, 9]
```

2026-12-03 6 → 2026-12-14 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `17bf936286e4` · [字段定义](../../DATASET.md)*
