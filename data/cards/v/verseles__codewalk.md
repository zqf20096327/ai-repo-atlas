# verseles/codewalk

⭐ 195 · Dart · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/verseles/codewalk) · 个人维护

**在手机/桌面/浏览器远程操控 OpenCode 等编程 Agent 的客户端**

CodeWalk 是一个跨平台客户端（Flutter 构建，覆盖 Android/Linux/macOS/Windows/Web），用于在任意设备上连接并操控运行在用户电脑或服务器上的编程 Agent（OpenCode、Codex、Claude Code、Antigravity CLI）。机制上通过 QR 码配对或 SSH 直连服务器，提供流式对话时间线、权限审批、Mermaid 图表渲染、语音输入（含 35MB 本地 tinyasr 模型）、Provider 配额显示、项目文件浏览与内置终端。限制：浏览器无法发起 SSH 连接，Codex/Claude Code/Antigravity 连接需 Android 或桌面应用；iOS 尚未支持。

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

- 通过 QR 码配对或 SSH 从手机/桌面/浏览器连接远程 Agent 服务器
- 原生渲染 28 种 Mermaid 图表、LaTeX 公式与 SVG，支持 PNG 导出
- 本地语音听写（tinyasr/Parakeet，语音不出设备）及 78 种语言支持
- 显示 Codex/Claude/Gemini 等订阅配额与 OpenRouter/DeepSeek 余额

## 适用场景

- 在工位启动任务后，用手机继续查看、批准命令或追加提示词
- 团队中在任意设备审批 Agent 的命令执行请求
- 在手机上通过语音听写向编程 Agent 下达指令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A native client for OpenCode, Codex, Claude Code and Antigravity, on your phone, desktop, and browser.**
> L11: Your computer or server runs the agents; CodeWalk lets you follow and steer them from any device. Start a task at y

## 星数曲线

```mermaid
xychart-beta
    title "verseles/codewalk 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-25"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-11-26 191 → 2026-12-25 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0433395b1843` · [字段定义](../../DATASET.md)*
