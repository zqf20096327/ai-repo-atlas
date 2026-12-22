# verseles/codewalk

⭐ 195 · Dart · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/verseles/codewalk) · 个人维护

**在手机/桌面/浏览器远程操控 OpenCode 等 AI 编码代理的客户端**

CodeWalk 是面向 OpenCode、Codex、Claude Code 和 Antigravity CLI 的跨平台客户端：代理在用户的电脑或服务器上运行，用户从手机、桌面或浏览器连接，查看对话流、审批命令、追加提示，或用队列/目标功能持续驱动代理。支持 Mermaid 图、LaTeX、语音听写与朗读、项目文件浏览与终端、模型与配额显示。通过 QR 码/配对链接连接本地或 SSH 服务器；提供 Android/Linux/macOS/Windows/Web 构建，服务器端按各代理 CLI 的最低版本要求运行。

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

- 支持 OpenCode、Codex、Claude Code、Antigravity 四种代理服务器连接（部分走 SSH）
- 实时时间线对话：插话/排队、权限审批、子代理查看、撤销回退与分叉
- 本地语音听写（tinyasr 78 语言约 35 MB 下载、Parakeet v3），语音不离设备
- 显示订阅/余额配额（ChatGPT、Claude、Gemini、OpenRouter、DeepSeek 等）

## 适用场景

- 从手机跟进并干预电脑上运行的编码代理任务
- 在通勤时审批命令、发送下一条提示
- 多项目多服务器切换管理代理会话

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
    x-axis ["2026-11-23", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-22"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-11-23 191 → 2026-12-22 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4d918c675321` · [字段定义](../../DATASET.md)*
