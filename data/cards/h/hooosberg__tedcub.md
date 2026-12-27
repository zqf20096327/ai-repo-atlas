# hooosberg/tedcub

⭐ 18 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hooosberg/tedcub) · [官网](https://tedcub.hooosberg.com/) · 个人维护 · 中文 README

**本地优先的多智能体桌面聊天 OS，接入自有 AI CLI 与 API**

面向 macOS 与 Windows 的本地优先桌面聊天应用，核心是 'SOP over model'：以纯文本 SOP.md 与本地 SQLite 保存规则、工作流与经验记忆，可跨 Claude Code、Codex、OpenCode、Antigravity、自定义 API 与离线 Ollama 迁移。支持按聊天房间独立路由 Channel+Model、多智能体 DAG 并行流水线、KV-cache 复用降 token、三层安全权限（Read-Only/Ask/Full-Auto）、QR 配对的局域网移动端访问。安装提供 macOS DMG 与 Windows ZIP。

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

- SOP.md 纯文本记忆与 SOP Graph，跨 CLI/API 迁移
- Bring-Your-Own-AI：外部 CLI、OpenAI 兼容 API、离线 Ollama 三类按房间路由
- 三层安全权限与针对破坏性命令的防火墙、232 项红队测试
- KV-cache 复用与 token 优化（自称 -48%–57%）

## 适用场景

- 把已有的 Claude Code/Codex 等 CLI 接入桌面聊天界面统一管理
- 为长任务团队配置多智能体并行流水线并中途介入调整
- 在无付费订阅时用内置测试网关快速试用
- 希望 SOP/记忆留在本地磁盘、可随模型更换迁移

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3:  SOP over model: Local-First Multi-Agent Desktop Chat OS for macOS &amp; Windows
> L40: |**Bring-Your-Own-AI 4-Category Per-Room Routing**|Plug in what you already own: **External CLIs** (`Claude Code`, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `cb83f28012ec` · [字段定义](../../DATASET.md)*
