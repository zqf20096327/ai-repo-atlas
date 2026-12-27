# verseles/codewalk

⭐ 195 · Dart · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/verseles/codewalk) · 个人维护

**跨设备远程操控 OpenCode/Codex/Claude Code 等 agent 的客户端**

用 Flutter 构建的原生客户端，运行于手机、桌面和浏览器：用户在电脑或服务器上运行 OpenCode、Codex、Claude Code 或 Antigravity CLI 等 agent，CodeWalk 通过 QR 配对或 SSH 从任意设备跟随对话、批准命令、发送后续提示。提供 Mermaid 图渲染、LaTeX、语音输入（系统识别或本地 ASR 模型）、provider 配额显示、Git worktree 隔离会话、MCP 服务器管理等功能。要求服务端达到指定 agent CLI 最低版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 Android/Linux/macOS/Windows/Web 多端，通过 SSH 或配对连接服务端 agent
- 本地语音识别模型 tinyasr/Parakeet v3，语音不出设备
- Mermaid 28 种图原生渲染、LaTeX、媒体画廊等富回复展示
- 显示 Codex/Claude/Gemini/Copilot 等订阅配额与 OpenRouter/DeepSeek 余额

## 适用场景

- 在手机上跟进并操控电脑上运行的编码 agent 会话
- 远程批准 agent 的命令执行或发送下一条提示
- 通勤或开车时用语音与 agent 交互

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A native client for OpenCode, Codex, Claude Code and Antigravity, on your phone, desktop, and browser.**
> L11: Your computer or server runs the agents; CodeWalk lets you follow and steer them from any device. Start a task at y
> L13: CodeWalk 2 needs **OpenCode 2.0.20 or later**, **Codex 0.166 or later**, **Claude Code 2.1.322 or later**, or **Ant

## 星数曲线

```mermaid
xychart-beta
    title "verseles/codewalk 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-27"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-11-28 191 → 2026-12-27 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `414f2013e1e7` · [字段定义](../../DATASET.md)*
