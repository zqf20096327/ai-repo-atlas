# hooosberg/tedcub

⭐ 17 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hooosberg/tedcub) · [官网](https://tedcub.hooosberg.com/) · 个人维护 · 中文 README

**macOS/Windows 本地优先多智能体桌面聊天 OS，接入自有 AI**

基于 SOP.md 协议的本地优先多智能体桌面聊天应用，支持 macOS 与 Windows。用户接入自有的外部 CLI（Claude Code、Codex、OpenCode、Antigravity）、任意 OpenAI 兼容 API 或离线 Ollama，每个聊天房间独立配置通道与模型。核心机制包括：纯文本 SOP.md + 本地 SQLite 作为跨 CLI 迁移的记忆层、DAG 并行多智能体流水线与任务思维导图、KV-cache 复用与 token 优化视图、Read-Only/Ask/Full-Auto 三级权限与 215 向量命令防火墙。提供 DMG/ZIP 安装包，内置仅测试用免费网关供无 API key 试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按房间独立路由外部 CLI / 自定义 API / 离线 Ollama 四类接入
- SOP.md 纯文本记忆与本地 SQLite 存储，可跨 CLI 迁移
- DAG 并行波次的多智能体群聊流水线与任务思维导图
- 三级权限预设与 215 向量红队命令防火墙

## 适用场景

- 把已订阅的 Claude Code、Codex 等 CLI 接入图形化聊天界面
- 在本地磁盘管理跨模型的 SOP 规则与踩坑记忆
- 多智能体并行执行长任务并中途暂停或调整方向
- 无付费订阅时用内置测试网关快速试用

## 场景标签

`多智能体` `聊天机器人` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  SOP over model: Local-First Multi-Agent Desktop Chat OS for macOS &amp; Windows
> L40: |**Bring-Your-Own-AI 4-Category Per-Room Routing**|Plug in what you already own: **External CLIs** (`Claude Code`, 
> L32: > **Why Tedcub stays minimal:** Tedcub hides terminal, MCP, and sandbox complexity behind a familiar desktop chat a

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/tedcub 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 8 --> 19
    line [9, 12, 15, 16, 17, 18, 17, 17]
```

2026-12-16 9 → 2026-12-27 17（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `9f4913b4bc4d` · [字段定义](../../DATASET.md)*
