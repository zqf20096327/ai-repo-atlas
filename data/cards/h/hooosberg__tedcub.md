# hooosberg/tedcub

⭐ 24 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hooosberg/tedcub) · [官网](https://tedcub.hooosberg.com/) · 个人维护 · 中文 README

**macOS/Windows 多智能体桌面聊天 OS，本地 SOP.md 记忆**

本地优先的桌面多智能体聊天应用，用户自带模型接入：外部 CLI（Claude Code/Codex/OpenCode/Antigravity）、OpenAI 兼容 API、离线 Ollama 三类按房间独立路由。核心机制是以磁盘上的纯文本 SOP.md 与本地 SQLite 作为跨模型迁移的记忆层，附带 KV 缓存复用与 token 优化视图、三级权限（Read-Only/Ask/Full-Auto）与硬阻断规则、局域网手机 PWA 伴侣。提供 macOS DMG 与 Windows ZIP 安装包，MIT 许可，内置仅测试用的免费网关供无 API key 试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- SOP.md 纯文本记忆 + 本地 SQLite，可跨模型/CLI 迁移
- BYO-AI 四类按房间路由：外部 CLI、自定义 API、离线 Ollama
- 三级安全边界（Read-Only/Ask/Full-Auto）与灾难性操作硬阻断
- KV 缓存复用与 token 优化统计视图

## 适用场景

- 在桌面聊天界面统一管理已订阅的多个 AI CLI 与 API
- 把团队工作流规则沉淀为可迁移的 SOP.md 文件
- 无 API 订阅时用内置测试网关快速试用
- 需要人在环确认或全自动模式的长时间 agent 任务

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3:  SOP over model: Local-First Multi-Agent Desktop Chat OS for macOS &amp; Windows
> L30: > Models, subscriptions, and CLIs change every year. Your plain-text rules, workflows, and pitfall memory (SOP.md +
> L40: |**Bring-Your-Own-AI 4-Category Per-Room Routing**|Plug in what you already own: **External CLIs** (`Claude Code`, 

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/tedcub 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 25
    line [9, 12, 15, 16, 17, 18, 17, 18, 23, 24, 24]
```

2026-12-16 9 → 2027-01-02 24（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `4b93e37a2e3e` · [字段定义](../../DATASET.md)*
