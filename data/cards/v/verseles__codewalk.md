# verseles/codewalk

⭐ 195 · Dart · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/verseles/codewalk) · 个人维护

**跨平台客户端：在手机/桌面/浏览器远程操控 OpenCode 等 AI 编码代理**

Flutter 构建的原生客户端，用户在自己电脑或服务器上运行 OpenCode、Codex、Claude Code、Antigravity 等编码代理，CodeWalk 提供从手机、桌面或浏览器连接、跟随对话、审批命令、继续提问的界面。通过二维码配对或 SSH 连接服务器，支持 Mermaid 图表渲染、LaTeX、语音输入/朗读、Provider 用量配额显示、会话管理（倒回/分叉/队列）、Git worktree 隔离副本、文件浏览与终端。代理本体在用户服务器上运行，客户端本地不装代理。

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

- 支持 OpenCode/Codex/Claude Code/Antigravity 四类代理服务端，可经 SSH 或浏览器 CORS 直连
- Mermaid 28 种图表原生渲染，LaTeX/SVG/图片画廊富内容显示
- 语音输入支持系统识别、本地模型（tinyasr/Parakeet，语音不出设备）及 OpenAI 兼容在线服务
- 显示订阅/余额类 Provider 配额与上下文占用、费用

## 适用场景

- 在工位启动编码任务，通勤时用手机查看结果并审批下一条命令
- 开车时通过语音与代理对话并听取回答
- 从浏览器直接访问自己服务器上的 OpenCode 会话
- 在独立 Git worktree 中开新会话以隔离代码改动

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
    x-axis ["2026-11-27", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-26"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-11-27 191 → 2026-12-26 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9b6a2c87f500` · [字段定义](../../DATASET.md)*
