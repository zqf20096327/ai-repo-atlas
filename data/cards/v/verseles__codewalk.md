# verseles/codewalk

⭐ 195 · Dart · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/verseles/codewalk) · 个人维护

**在手机/桌面/浏览器远程跟进并操控代码 Agent 的客户端**

Flutter 构建的跨平台客户端，让用户从手机、桌面或浏览器连接并操控运行在自己电脑或服务器上的编码 Agent（OpenCode、Codex、Claude Code、Antigravity）。提供会话流式时间线、命令审批、Mermaid/LaTeX 渲染、语音输入（系统/本地 tinyasr 与 Parakeet 模型/在线服务）、车用模式、提供商额度显示、Git worktree 分支会话、项目文件浏览与终端。Agent 须先在服务器上运行；Codex/Claude Code/Antigravity 经 SSH 连接需 Android 或桌面应用，浏览器无法建立 SSH 连接。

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

- Android/Linux/macOS/Windows/Web 多平台构建，桌面应用内置更新
- 连接 OpenCode/Codex/Claude Code/Antigravity 服务器，跨设备审批命令与继续对话
- 本地语音识别模型 tinyasr（约 35 MB、78 种语言）与 Parakeet v3，语音不出设备
- 显示订阅与余额类提供商额度及会话上下文占用、成本、缓存占比

## 适用场景

- 在工位启动编码任务，通勤时用手机查看结果并批准命令
- 从手机或浏览器远程操控跑在服务器上的 Claude Code 会话
- 在无网环境用本地语音模型口述提示词
- 在会话中查看 Agent 生成的图表、图像与代码差异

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
    x-axis ["2026-11-30", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-29"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-11-30 191 → 2026-12-29 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4077c74289bb` · [字段定义](../../DATASET.md)*
